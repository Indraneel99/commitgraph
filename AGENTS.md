# AGENTS.md

Operating notes for coding agents working in CommitGraph. Read this file first, then the docs it points at. Prefer the code when a doc and the code disagree, and fix the doc in the same change.

## What this product does

CommitGraph connects a user's Gmail (and Outlook) account, stores raw mail and calendar items, normalizes them, and runs a LangGraph pipeline that extracts commitments and job-application updates. A Next.js dashboard lets the user review low-confidence items, track commitments, read daily briefs, and manage connected accounts.

The product is two processes plus two background loops:

- `backend/` FastAPI API (`app.main:app`)
- `frontend/` Next.js App Router UI
- Redis stream workers: `python -m worker.main normalizer` and `python -m worker.main extractor`
- Scheduler: `python -m scheduler.main` (sends due morning/night briefs every 30 seconds)

## Read order

1. This file.
2. [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the request and ingestion path you are about to touch.
3. [`PROGRESS.md`](./PROGRESS.md) before assuming a screen or endpoint works. Several UI calls do not match the mounted routes.
4. [`docs/DATA_MODEL.md`](./docs/DATA_MODEL.md) before writing SQL or adding columns.
5. The module you are changing. Long comments in `backend/app/agents/pipeline.py` and `backend/app/services/llm.py` are part of the design, not leftover notes.

## Repo map

```text
backend/app/routes/       HTTP handlers. Thin. Auth via get_current_user.
backend/app/services/     OAuth, ingest, normalize, store, reconcile, briefs, LLM.
backend/app/agents/       LangGraph extraction (commitments and job applications).
backend/app/middleware/   JWT dependency get_current_user.
backend/app/core/         Settings and logging.
backend/worker/           Redis consumers.
backend/scheduler/        Brief delivery loop.
backend/migrations/       Ordered SQL. 001–012 are already applied in real databases.
frontend/src/app/         One route per screen.
frontend/src/lib/api.ts   The only HTTP client. Add new calls here.
frontend/src/lib/types.ts Shared response types.
.github/workflows/        Lint/build checks and deploy to Cloud Run and Vercel.
```

There is no automated test suite. Backend CI is Ruff plus `compileall`. Frontend CI is `npm run lint` and `npm run build`.

## Commands

Local stack (Postgres, Redis, API, both workers, scheduler, frontend):

```bash
docker compose up --build
```

The API container reads `backend/.env`. Copy `backend/.env.example` and fill secrets locally. Never commit `.env`.

API only, from `backend/` with a virtualenv:

```bash
pip install -e .
uvicorn app.main:app --host 0.0.0.0 --port 8000
python -m worker.main normalizer
python -m worker.main extractor
python -m scheduler.main
```

Frontend only, from `frontend/`:

```bash
npm install
npm run dev
```

`NEXT_PUBLIC_API_URL` defaults to `http://localhost:8000`.

Checks match CI:

```bash
cd backend && ruff check . && python -m compileall app worker scheduler
cd frontend && npm run lint && npm run build
```

Python is 3.12. The frontend is Next.js 16 and React 19.

## Invariants

- Add a new file `backend/migrations/0NN_description.sql`. Do not edit `001`–`012` after they have been applied. Docker Compose only runs those files when the Postgres volume is first created, so an existing local volume will not pick up a new file until you apply it yourself.
- Dashboard queries scope rows with `accounts.user_id`. Commitments themselves have no `user_id`. A query that skips the account join will leak another user's mail-derived data.
- OAuth tokens in `accounts` are encrypted. Use the existing crypto helpers in `backend/app/core/security.py`. Do not log access tokens, refresh tokens, or raw email bodies.
- Text sent to the LLM goes through `backend/app/services/privacy_guardrails.py` (quoted history, signatures, phone numbers, SSNs, card-like numbers). Do not call LiteLLM with unsanitized body text.
- Confidence at or above `commitment_confidence_threshold` (default `0.8`) is stored as `confirmed`. Below that, status is `detected` and a `review_queue` row is created.
- Duplicate commitments are evidence links, not new rows. Follow `find_duplicate_commitment` in `backend/app/services/reconciliation.py` before inserting.
- Workers ack a Redis message only after success. A failure must leave the message unacked so it is retried. Do not ack in a `finally` that also handles the error.
- Auth is a Bearer JWT from `localStorage`, attached in `frontend/src/lib/api.ts`. There is no cookie session. New protected routes use `Depends(get_current_user)`.
- CORS allowlist is hardcoded in `backend/app/main.py` (`http://localhost:3000` and `https://commitgraph-tau.vercel.app`). A new web origin needs to be added there.

## Where to change what

| Task | Start here |
| --- | --- |
| New dashboard endpoint | `backend/app/routes/api.py`, then `frontend/src/lib/api.ts` |
| Extraction prompt or output shape | `backend/app/agents/extraction.py` and `backend/app/services/schemas.py` |
| Model choice or fallback | `ROUTING_TABLE` in `backend/app/services/llm.py` |
| Gmail or Outlook ingest | `gmail_ingest.py` / `outlook_ingest.py`, then the normalizer worker |
| Job applications | `job_extraction.py` and `job_application_processor.py` |
| Brief content or delivery | `daily_briefs.py`, `brief_delivery.py`, `scheduler/main.py` |
| Screen layout | `frontend/src/app/<route>/page.tsx` and `frontend/src/components/Sidebar.tsx` |
| Settings / env | `backend/app/core/config.py` and `backend/.env.example` together |

`backend/app/main.py` is the router mount list. A new router does nothing until it is imported from its own module and included once.

## Keep this harness true

When a change alters behavior, routes, tables, workers, or a known gap:

- Update [`PROGRESS.md`](./PROGRESS.md) if the status of a feature changes.
- Update [`ARCHITECTURE.md`](./ARCHITECTURE.md) if a new service, stream, route group, or screen appears.
- Update [`docs/DATA_MODEL.md`](./docs/DATA_MODEL.md) when a migration adds or changes a table or column.

Do not invent roadmap items in `PROGRESS.md`. Record only what the code does and what you verified is unfinished.

## Do not

- Commit `backend/.env`, `frontend/.env*`, service-account JSON, or OAuth client secrets.
- Reformat unrelated files. Match the style of the file you are editing.
- Add a second HTTP client in the frontend. Extend `api` in `frontend/src/lib/api.ts`.
- Bypass `privacy_guardrails` to "give the model more context."
- Treat `backend/app/routes/gmail_send.py` or `backend/app/routes/admin.py` as live just because the files exist. See `PROGRESS.md`.
