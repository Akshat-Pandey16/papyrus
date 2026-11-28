# Papyrus

A self-hostable web app for common PDF tasks. Every tool runs as a background job: the React front end uploads the file to S3-compatible storage, the FastAPI API queues a Celery job, and a worker writes the result back to storage for download.

## Status

Alpha. It runs locally and there is no public deployment. Visitors do not need an account: opening a tool page creates an anonymous session, and anonymous accounts are deleted after 24 hours. Test coverage is thin (two backend test modules and one front-end test file).

## Tools

- Organize: merge, split, rotate, reorder pages.
- Optimize: compress, OCR, grayscale, repair.
- Convert: PDF to JPG or PNG, images to PDF, Office documents to PDF, PDF to Word.
- Secure: add a password (AES-256), remove a known password, redact.
- Edit and sign: watermark, page numbers, crop, edit (text, freehand drawing, white-out boxes), sign.

Sign stamps a drawn or typed signature onto the page. It is a visual mark, not a cryptographic digital signature. Redact renders each page that has redaction boxes to an image, so the covered content is removed and those pages lose their text layer.

## Privacy

- The browser uploads files straight to object storage through presigned URLs, so the API never receives file bytes.
- Celery beat tasks (`apps/api/src/papyrus_api/workers/beat_schedule.py`) delete inputs and outputs after 24 hours, unconfirmed uploads after about an hour, and anonymous accounts after 24 hours.
- With `ZERO_RETENTION_MODE=true`, or the per-job `zero_retention` flag, the worker deletes the input when the job ends and the output is deleted two minutes after its download link is issued.
- The logging setup (`apps/api/src/papyrus_api/core/logging.py`) replaces passwords, tokens, cookies and document content fields with `***REDACTED***`.

## Stack

- Web: React 19, Vite 8, TypeScript, Tailwind CSS 4, TanStack Router and Query, Zustand, React Hook Form with Zod, pdf.js for page thumbnails.
- API and workers: Python 3.13, FastAPI, Pydantic 2, SQLAlchemy 2 (async, asyncpg), Alembic, Celery on Redis, pikepdf.
- Data: PostgreSQL 18, Redis 8, S3-compatible storage (LocalStack in development).
- Tooling: uv, bun, Ruff, mypy, Biome, pytest, Vitest.

## Requirements

- Docker Engine with the Compose v2 plugin.
- Python 3.13 with uv, and Node 24+ with bun 1.3+. `make setup` installs them if they are missing.
- System tools on the worker host for some PDF tools:

| Tool | Needs |
| --- | --- |
| OCR | ocrmypdf, Tesseract, Ghostscript |
| Grayscale, and the medium, high and extreme compression presets | Ghostscript (compression falls back to pikepdf without it) |
| Repair | qpdf |
| Office to PDF, PDF to Word | LibreOffice (`soffice`) |

If a binary is missing, that tool's jobs fail with `ocr_not_configured`, `ghostscript_not_configured` or `tool_not_configured`, and the other tools keep working. `make setup` installs Ghostscript, qpdf, ocrmypdf and Tesseract with apt, dnf, pacman or Homebrew. It does not install LibreOffice. The worker image (`infra/docker/worker.Dockerfile`) includes all of them, with English OCR data only.

The OCR tool offers English, French, German, Spanish, Italian, Portuguese, Dutch, Chinese (Simplified), Japanese, Korean, Hindi and Arabic. Each language other than English needs its Tesseract language pack, for example on Debian or Ubuntu:

```bash
sudo apt install -y tesseract-ocr-fra tesseract-ocr-deu
tesseract --list-langs
```

Restart the worker after installing system tools.

## Quick start

```bash
make setup
```

This installs the toolchains, starts Postgres, Redis and LocalStack with Docker Compose (`compose.yaml`), copies `.env.example` to `.env`, installs the Python and JS dependencies and applies the migrations. Run `bash scripts/setup.sh` directly to pass `ASSUME_YES=1` (no prompt) or `SKIP_SYSTEM=1` (skip OS packages).

Docker Compose runs only the infrastructure. Start each app process in its own terminal:

```bash
make api      # FastAPI on http://localhost:8000 (OpenAPI docs at /docs in development)
make worker   # Celery worker on the default, pdf, pdf-heavy and cleanup queues
make beat     # Celery beat: file cleanup and stale-job checks
make web      # Vite on http://localhost:5173
```

Other targets: `make infra-down` (keeps data), `make infra-reset` (deletes the volumes), `make db-upgrade`, `make openapi` (refreshes `packages/shared-types`). `make help` lists them all.

## Checks

```bash
make lint typecheck test
```

CI (`.github/workflows/ci.yml`) runs Ruff, mypy and pytest for the API, Biome, `tsc`, Vitest and a production build for the web app, and a Trivy scan.

## Configuration

Settings come from environment variables or `.env`. See `.env.example` for the common ones and `apps/api/src/papyrus_api/core/config.py` for every setting and its default. `JWT_SECRET` must be set to a strong value outside development and test. Default limits: 25 MiB per file and 10 jobs a day for anonymous users, 500 MiB and 200 jobs a day for signed-in users (`ANON_MAX_FILE_BYTES`, `USER_MAX_FILE_BYTES`, `ANON_DAILY_JOB_QUOTA`, `USER_DAILY_JOB_QUOTA`).

## Deployment

The supported setup is the one above: Docker Compose for the infrastructure and the app processes run with `make`. `infra/` also holds Dockerfiles for the API, worker and web images, a plain Kubernetes manifest (`infra/helm/manifests.yaml`) and a Terraform file for the S3 buckets (`infra/terraform/s3.tf`). They are untested examples, and CI does not build or deploy them.

## Layout

```
apps/api/               FastAPI app and Celery workers (papyrus_api)
apps/web/               React single-page app
packages/shared-types/  TypeScript API types built from the OpenAPI schema
infra/                  Dockerfiles, nginx config, Kubernetes and Terraform examples
docs/                   Engineering guide, contributing, API, architecture and operations notes
scripts/                Development scripts (setup, database reset, seed)
```

## Contributing

Read [`docs/engineering-guide.md`](./docs/engineering-guide.md) and [`docs/contributing.md`](./docs/contributing.md). Use Conventional Commits and keep each PR to one logical change.

## License

Apache-2.0. See [LICENSE](./LICENSE).
