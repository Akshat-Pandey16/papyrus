# Engineering guide

How Papyrus is put together and the rules a change has to follow. Setup and run commands are in the [README](../README.md); the PR workflow is in [contributing.md](contributing.md).

## Product priorities

Papyrus is built for a visitor who wants to finish one PDF task in under a minute without signing up. Accounts add a dashboard and settings, but they are never required to use a tool. When a trade-off comes up, protect these:

1. No sign-up wall. Opening a tool page creates an anonymous session (`POST /api/v1/auth/anonymous`).
2. Page thumbnails render in the browser with pdf.js as soon as a file is dropped.
3. The result downloads automatically when the job succeeds.
4. The privacy claims stay true: uploads go straight to object storage, logs redact sensitive fields, anonymous accounts are deleted after 24 hours, and zero-retention mode deletes files right after use.

## Repository layout

A monorepo with bun workspaces (`apps/*`, `packages/*`) for JavaScript and a uv workspace (`apps/api`) for Python. The `Makefile` wraps every dev command, `compose.yaml` runs the dev infrastructure, the root `pyproject.toml` holds the Ruff and mypy config, and both lockfiles (`uv.lock`, `bun.lock`) are committed.

Do not add top-level directories. Do not add `index.ts` barrel files, except a package entry point such as `packages/shared-types/src/index.ts`.

## Backend

Code lives in `apps/api/src/papyrus_api/`. Calls go one way: `api/v1` → `services` → `repositories` → `domain`. A layer never skips one or calls upward.

| Path | Contents |
| --- | --- |
| `api/v1/` | One router per resource (`auth`, `users`, `documents`, `jobs`, `health`). Parse input, resolve the principal, call a service, return a schema. No business logic. |
| `services/` | Business logic. Services own the transaction and call `commit()`. |
| `services/pdf/` | One module per PDF operation: a plain function from an input path to an output path. No database, Redis, S3, FastAPI or Celery imports. |
| `repositories/` | Data access. Repositories call `flush()`, never `commit()`. |
| `domain/` | SQLAlchemy models by context: `identity`, `documents`, `jobs`, `audit`. |
| `schemas/` | Pydantic models for the wire. ORM models are never returned directly. |
| `core/` | Settings, security helpers, logging, errors, rate limiting, cookies, IDs, pagination, telemetry. |
| `middleware/` | Request ID, security headers, request body size limit (1 MiB). |
| `workers/` | Celery app, beat schedule, the worker event loop and the tasks. |
| `integrations/` | Redis, ClamAV and email clients. |

Rules:

- Async all the way: no `requests`, no sync database driver, no `time.sleep`. Blocking work such as pikepdf calls runs through `anyio.to_thread.run_sync`.
- The database engine, Redis pool and S3 client exist once per process, never per request or per task. The API opens and closes them in `lifespan.py`, workers in `workers/runtime.py`, and `services/storage_service.py` shares one aioboto3 client.
- Validate at the edge and trust the data inside. Request models forbid unknown fields (`extra="forbid"`); the strict base model is `StrictModel` in `schemas/common.py`.
- JSON keys are `snake_case` on the wire. The web app maps them to `camelCase` in each feature's `api.ts`.
- Tenant tables (`documents`, `jobs`) get `organization_id` from `TenantMixin`. Repository methods that serve users take `organization_id` and filter on it. There is no helper that reads across tenants.
- Lists use cursor pagination on `(created_at, id)` (see `GET /api/v1/jobs`), never `OFFSET`. Every list query has a `LIMIT`.
- No N+1 queries: load related rows with a join or one `WHERE id IN (...)`.
- Do not hold a database session open across an external HTTP call.

### Errors

Raise an `AppError` subclass from `core/errors.py`, or one defined next to the tool (for example `OcrNotConfiguredError` in `services/pdf/ocr.py`). Each sets a `code` and an `http_status`. One exception handler turns every error into the same envelope, so services never raise `HTTPException`:

```json
{
  "error": {
    "code": "document_not_found",
    "message": "Document not found.",
    "details": {},
    "request_id": "..."
  }
}
```

The front end branches on `code`. Every response, including errors, carries `X-Request-ID`.

### Auth

- Access token: an HS256 JWT (15 minutes by default) sent as `Authorization: Bearer`. The web app keeps it in memory only.
- Refresh token: an opaque random string, stored only as an HMAC-SHA256 hash (`hash_opaque_token` in `core/security.py`, keyed with `TOKEN_PEPPER` or else `JWT_SECRET`). It travels in an httpOnly cookie scoped to `/api/v1/auth`, `SameSite=Strict` by default and `Secure` outside development. Set and clear it only through `core/cookies.py`.
- Each refresh rotates the token. Presenting a revoked token revokes its whole family and forces a new sign-in.
- Passwords are hashed with argon2 (defaults `t=2`, `m=19456`, `p=1`, configurable) and rehashed on login when the parameters change.
- Compare secrets with `secure_equals`, which wraps `hmac.compare_digest`.
- Anonymous users are real `User` and `Organization` rows with `is_anonymous=true`. Routes pass `user.is_anonymous` to the service, which applies the anonymous size, page and quota limits.
- Abuse-prone routes declare `rate_limit(scope, limit, window_seconds)` from `api/deps.py`: a fixed window counted in Redis by a Lua script. `X-Forwarded-For` is honoured only from `TRUSTED_PROXIES`.
- `EventSource` cannot send headers, so the job event stream (`GET /api/v1/jobs/{id}/events`) authenticates with a short-lived, job-bound cookie from `POST /api/v1/jobs/{id}/events/ticket`.

### Workers

- `workers/celery_app.py` uses late acks, `task_reject_on_worker_lost`, prefetch 1, a new child process every 200 tasks and a 15-minute hard time limit. Queues: `default`, `pdf`, `pdf-heavy` (OCR, PDF to images, images to PDF, redact, both conversions, grayscale) and `cleanup`.
- `workers/runtime.py` runs one asyncio loop per worker process, and tasks submit coroutines with `run_async(coro)`. Never call `asyncio.run()` in a task: it would tear down the engine, the Redis pool and the S3 client.
- A Redis lock (`job:lock:<job_id>`) keeps a retried task from running twice. Workers publish job state on `job-events:<job_id>`, which the SSE endpoint forwards. Cancelling sets `job:cancel:<job_id>`.
- Celery beat (`workers/beat_schedule.py`) deletes expired outputs (every 15 minutes), expired inputs and orphaned uploads (every 30 minutes), anonymous accounts and dead auth tokens (hourly), and fails jobs stuck in pending or running (every 5 minutes).

### PDF tools

A tool is made of:

- a function in `services/pdf/<tool>.py` that maps pikepdf's `PasswordError` to `PdfEncryptedError` and `PdfError` to `PdfMalformedError`, and returns a result dataclass with sizes and stats;
- a Celery task named `papyrus.pdf.<tool>`. Single-file tools use `_make_task` and `_run_simple_job` in `workers/tasks/pdf_tools.py`. Compress and merge live in `pdf_pipeline.py`; images to PDF, sign and edit in `pdf_compose.py`;
- a `JobKind` value and a `create_<tool>_job` method on `JobService`, which checks the size and page limits, reserves quota and enqueues the task;
- a route in `api/v1/jobs.py`.

Job creation is idempotent. `(organization_id, idempotency_key)` has a unique partial index, and a replay returns the existing job with 200 instead of 201.

Tools that need a system binary (Ghostscript, ocrmypdf, qpdf, LibreOffice) find it with `shutil.which` and fail the job with a `*_not_configured` code when it is missing, without affecting the other tools. Some of these lookups are cached per process, so the worker needs a restart after a binary is installed.

### Adding a PDF tool

Backend:

1. Write the function in `services/pdf/<tool>.py` and a unit test in `apps/api/tests/unit/` with a small fixture PDF.
2. Add the `JobKind` value in `domain/jobs/enums.py` and to `JobKindLiteral` in `schemas/jobs.py`. Add a migration that extends the Postgres enum, as `20260701_1000_repair_grayscale_kinds.py` does.
3. Add the request schema in `schemas/jobs.py`.
4. Add the task with `_make_task(...)` in `workers/tasks/pdf_tools.py`. Route it to `pdf-heavy` in `celery_app.py` if it is CPU- or memory-heavy.
5. Add `create_<tool>_job` on `JobService` (through `_create_simple_job`) and a download filename suffix in `_SUFFIX_BY_KIND`. To support retry, add the kind to `_SIMPLE_RETRY_TASKS` and `_SIMPLE_RETRY_KEYS`.
6. Add the route in `api/v1/jobs.py` with `dependencies=_SUBMIT_LIMITS`, passing `user.is_anonymous` and `zero_retention`.
7. Run `make openapi` to refresh `packages/shared-types`.

Frontend:

1. Add the mutation hook in `features/pdf-tools/api.ts`, and the kind to `JobKind` in `features/pdf-compress/types.ts` and `UploadKind` in `features/pdf-compress/store.ts`.
2. Add the tool id to `ToolId` in `features/studio/types.ts`, and entries to `TOOL_ORDER`, `TOOLS` and `TOOL_CATEGORY` in `features/studio/tools.ts`.
3. Add the panel in `features/studio/tools/<tool>-tool.tsx` and its `case` in `features/studio/studio.tsx`.
4. Add the route `app/routes/tools/<tool>.tsx`: call `ensureAnonymousSession()` in `beforeLoad` and render `<Studio initialTool="<tool>" />`.
5. Add the page to the prerender list in `scripts/prerender.mjs` and its text to `scripts/seo-content.json`.

### Database

- Models use typed `Mapped[...]` columns and the mixins in `db/mixins.py`: `IdMixin` (UUIDv7 primary key from `uuid-utils`), `TimestampMixin` (`created_at`, `updated_at`), `SoftDeleteMixin` (`deleted_at`) and `TenantMixin` (`organization_id`, cascade delete).
- Naming: plural `snake_case` tables, `<singular>_id` foreign keys, `is_*` or `has_*` booleans, `*_at` timestamps (timezone-aware, UTC). Constraint and index names come from the naming convention in `db/base.py` (`ix_`, `uq_`, `ck_`, `fk_`, `pk_` prefixes).
- Index every foreign key, since Postgres does not do it automatically, and every column used for a lookup. Composite indexes for tenant queries lead with `organization_id`. Use a partial index for a small active subset (for example `WHERE revoked_at IS NULL`). Every index needs a query that uses it.
- Every model change ships with an Alembic migration that has a downgrade (`make db-revision m="..."` autogenerates one). Import new models in `domain/<context>/__init__.py` so autogenerate sees them.

## Frontend

Code lives in `apps/web/src/`.

| Path | Contents |
| --- | --- |
| `app/` | Router, providers and file-based routes in `app/routes/` (the router plugin writes `routeTree.gen.ts`; do not edit it) |
| `features/studio/` | The tool workspace: dropzone, page canvas, one panel per tool, job runner |
| `features/pdf-tools/`, `features/pdf-compress/`, `features/pdf-merge/` | Job API hooks, upload hooks and stores used by the studio |
| `features/auth/`, `features/account/` | Session bootstrap, auth store and forms, account settings |
| `components/` | `ui/` primitives (shadcn style, on Radix), `layout/`, `shared/`, `theme/` |
| `lib/` | Axios client and query client (`lib/api/`), the pdf.js loader, helpers |
| `stores/` | The persisted Zustand UI store |

Rules:

- TanStack Query owns server state. Do not fetch data in `useEffect`; effects only sync with systems outside React (EventSource, XHR, idle callbacks).
- Define query keys as tuples per feature, and fire independent queries in parallel rather than as a waterfall.
- The Axios client (`lib/api/client.ts`) attaches the bearer token and runs one shared refresh on a 401. Only safe requests are replayed after a refresh, unless the request sets `_allowReplay: true`.
- Errors arrive as `ApiError`. Branch on `error.code`, never on the message text.
- Subscribe to Zustand stores with a selector (`useUiStore((s) => s.theme)`), not by destructuring the whole store.
- Forms use React Hook Form with a Zod schema; types come from `z.infer`.
- Components must survive the React Strict Mode double effect.
- Pages work at 360 px wide and after a hard refresh.
- Load heavy libraries lazily: pdf.js only through `lib/pdf/pdfjs.ts`, devtools only in development.

## Code style

- Python: `snake_case` modules, functions and variables, `PascalCase` classes, `UPPER_SNAKE` constants, a leading `_` for private names.
- TypeScript: `kebab-case.tsx` files with `PascalCase` exports (`dropzone.tsx` exports `Dropzone`), hooks in `use-*.ts`, `camelCase` functions and variables, booleans named `is*`, `has*`, `can*` or `should*`.
- No comments and no docstrings. Names and types carry the meaning; longer explanations go in `docs/` or the OpenAPI schema. Lint suppressions (`noqa`, `biome-ignore`) are the exception.
- No commented-out code, and no `TODO` without an issue link (`# TODO(#123): ...`).
- No unnamed numeric literals. Limits go in `core/config.py` or a named constant.
- Configuration comes from environment variables only.
- API routes live under `/api/v1`. Resources are plural nouns (`/jobs`, `/documents`) and multi-word paths use kebab-case (`/jobs/page-numbers`).
- Dependencies stay on the latest stable releases (`make upgrade`). A PR that holds one back says why.

## Definition of done

1. `make lint typecheck test` passes and `make build` succeeds.
2. Model changes include a migration, and new foreign keys and tenant queries are indexed.
3. New logic has tests.
4. No secrets, personal data or document content in logs, responses or fixtures. A new sensitive log key goes into `_REDACTED_KEYS` in `core/logging.py`.
5. New endpoints and tasks bind `request_id`, `user_id`, `organization_id` and, where relevant, `job_id` to the structlog context, and log one event per significant outcome (such as `jobs.tool.succeeded` or `jobs.merge.failed`), not one per step.

## Open questions

- Real-time channel: SSE today; WebSocket is the alternative.
- HTTP client: Axios today; ky or native fetch are the alternatives.
- PDF engine for each new tool: pikepdf, pypdf, qpdf or Ghostscript.
- Auth: keep the built-in auth or delegate to Authentik or Keycloak over OIDC.
