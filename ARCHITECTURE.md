# ARCHITECTURE.md

How CommitGraph runs. Paths below are from the repo root.

## Processes

| Process | Entry | Role |
| --- | --- | --- |
| API | `uvicorn app.main:app` | Auth, webhooks, dashboard JSON, watch setup, calendar sync |
| Normalizer worker | `python -m worker.main normalizer` | Consumes Redis stream `ingest:raw` |
| Extractor worker | `python -m worker.main extractor` | Consumes Redis stream `process:normalized` |
| Scheduler | `python -m scheduler.main` | Every 30s, sends due briefs |
| Web | Next.js on port 3000 | Dashboard and marketing landing |

Local wiring is `docker-compose.yml`. Postgres 16 and Redis 7 are the only datastores. Production uses Cloud Run for the API image and Vercel for the frontend. Workers and the scheduler are separate containers in Compose. The Cloud Run workflow in `.github/workflows/deploy-backend.yml` builds `backend/Dockerfile.prod` and deploys the service `commitgraph-api` in GCP project `commitgraph`, region `us-central1`. It does not deploy the workers.

Settings live in `backend/app/core/config.py` (`pydantic-settings`, env file `backend/.env`). Required fields with no default: `frontend_url`, `database_url`, `secret_key`, `encryption_key`. `redis_url` is annotated twice in that class. The later annotation, with default `redis://localhost:6379/0`, is the one Python keeps.

## Ingestion

```text
Gmail Pub/Sub push  -->  POST /api/webhooks/gmail
Outlook Graph       -->  POST /api/webhooks/outlook
                              |
                              v
                        Redis ingest:raw
                              |
                              v
                     normalizer worker
                     gmail_ingest / outlook_ingest
                              |
                              v
              source_items (raw provider payload)
              normalized_items (email or calendar_event)
                              |
                              v
                   Redis process:normalized
                              |
                              v
                      extractor worker
```

Gmail watch is started with `POST /gmail/watch/start`. Outlook watch is `POST /outlook/watch/start`. A manual Gmail normalize backfill is `POST /gmail/normalize/backfill`. Calendar pull is `POST /gcal/sync`, which fetches Google Calendar events with the same Google OAuth token and writes normalized calendar items. That route is not under `/api`.

Webhook handlers should stay short. They enqueue and return. Fetching and parsing happen in the worker so provider retries do not time out.

Stream names and consumer groups are settings:

- `stream_ingest_raw` = `ingest:raw`, group `normalizer`
- `stream_process_normalized` = `process:normalized`, group `extractor`

Both workers drain pending messages for their consumer before reading new ones (`XREADGROUP` id `0`, then `>`). Ack with `XACK` only after the handler returns.

## Extraction

`backend/worker/main.py` `_process_extraction` loads the normalized item, builds `ExtractionState`, and calls `extraction_graph.ainvoke`. The graph in `backend/app/agents/pipeline.py` is three nodes:

1. **extract** — `extract_commitments` in `backend/app/agents/extraction.py`. The LLM sees sanitized subject, body, and recipients.
2. **resolve** — `resolve_person` maps owner and target emails to `persons` rows and sets `is_self` from the connected account emails.
3. **store** — `find_duplicate_commitment`. A match adds an `evidence_links` row and does not insert a commitment. A new row is `confirmed` when `confidence_score >= commitment_confidence_threshold`, otherwise `detected` plus a `review_queue` row.

After the graph returns, the same worker calls `process_job_application_item`, which uses `backend/app/agents/job_extraction.py` and upserts `job_applications`.

LLM calls go through `llm_completion(task=...)` in `backend/app/services/llm.py`. The routing table:

| Task | Primary | Fallbacks |
| --- | --- | --- |
| `commitment_extraction` | `gpt-4o-mini` | Claude Haiku, Gemini 2.5 Flash |
| `job_application_extraction` | `gpt-4o-mini` | Claude Haiku, Gemini 2.5 Flash |
| `commitment_reconciliation` | Claude Sonnet | `gpt-4o` |
| `answer_synthesis` | Claude Sonnet | `gpt-4o` |

Daily budget defaults are `llm_daily_budget_usd = 2.00` and `llm_budget_alert_usd = 1.50`.

Direction is from the account owner's point of view: `outbound` if the owner made the commitment, `inbound` if someone else owes the owner something. Commitment types are `deliverable`, `follow_up`, `response_needed`, `meeting_prep`, `review`, `decision`, `other`.

## Auth

Two different Google flows:

- Sign-in: `/auth/google-signin/start` and `/callback`, plus email/password `/auth/signup` and `/auth/login`. Issues a JWT (`jwt_secret`, HS256, 24h default).
- Mailbox connect: `/auth/google/start` and `/callback`. Scopes are Gmail readonly, Calendar readonly, and Gmail send. Tokens are encrypted onto an `accounts` row linked by `user_id`.
- Microsoft mailbox: `/auth/microsoft/start` and `/callback`.

`get_current_user` in `backend/app/middleware/auth.py` reads `Authorization: Bearer`. The browser stores the token in `localStorage` and `frontend/src/lib/api.ts` attaches it. A 401 on a private page clears auth and sends the user to `/login`. Public paths must stay in `isPublicPath` or the landing page will bounce to login.

## HTTP surface

Mounted in `backend/app/main.py`:

| Prefix | Module | Purpose |
| --- | --- | --- |
| `/health` | `routes/health.py` | Liveness |
| `/auth` | `routes/auth_user.py` | Signup, login, `/me`, delete account |
| `/auth/google-signin` | `routes/auth_google_signin.py` | User login with Google |
| `/auth/google` | `routes/auth_google.py` | Connect Gmail |
| `/auth/microsoft` | `routes/auth_microsoft.py` | Connect Outlook |
| `/api/webhooks` | `webhooks_gmail.py`, `webhooks_outlook.py` | Provider push |
| `/gmail/watch`, `/outlook/watch` | watch routes | Start mailbox subscriptions |
| `/gmail/normalize` | `gmail_normalize.py` | Backfill |
| `/gcal` | `gcal_sync.py` | Calendar sync |
| `/api` | `routes/api.py` | Commitments, review, timeline, people, accounts, stats, digest, calendar-event create/delete |
| `/api` | `daily_briefs.py`, `brief_delivery.py`, `job_applications.py` | Briefs and applications |

`routes/gmail_send.py` (`POST /api/email/send`) and `routes/admin.py` (`POST /admin/reprocess/...`) define routers, but `main.py` imports `routes.api` again under those names. Those two routers are not mounted. See `PROGRESS.md`.

Dashboard list endpoints accept an `account_id` query when the UI filter is set. The filter state is `AccountFilterProvider`.

## Frontend

App Router pages:

| Path | Screen |
| --- | --- |
| `/` | Landing when logged out, dashboard when logged in |
| `/login` | Email and Google sign-in |
| `/auth/callback` | OAuth return |
| `/commitments` | Commitment list, reorder, status |
| `/review` | Low-confidence queue |
| `/timeline` | Evidence over time |
| `/persons` | People resolved from mail |
| `/calendar` | Calendar view |
| `/briefs` | Morning and night briefs |
| `/digest` | Weekly digest |
| `/applications` | Job applications |
| `/settings` | Connected accounts and brief delivery |

Shell: `AppShell`, `Sidebar`, `TopBar`, `AuthProvider`, `ThemeProvider`. The sidebar listens for `window` event `commitgraph:refresh` and reloads badge counts. UI primitives are in `frontend/src/components/ui/`. Marketing sections are in `frontend/src/components/marketing/`.

The client always talks to `NEXT_PUBLIC_API_URL` or `http://localhost:8000`. There is no Next.js rewrite proxy.

## Briefs

`daily_brief_runs` hold a morning or night markdown summary for a user and date. `brief_delivery_preferences` store channel (`email` or `sms`), destination, timezone (default `America/Denver`), and local send times. The scheduler calls `run_due_brief_deliveries`. Email goes out through the connected mailbox sender. SMS uses Twilio settings when the channel is `sms`.

## Deploy

- `.github/workflows/backend-checks.yml` — Ruff and compile on backend changes.
- `.github/workflows/frontend-checks.yml` — `npm ci`, lint, build.
- `.github/workflows/deploy-backend.yml` — on push to `main` that touches `backend/**`. Needs GitHub secret `GCP_SA_KEY`.
- `.github/workflows/deploy-frontend.yml` — on push to `main` that touches `frontend/**`. Needs `VERCEL_TOKEN` and `VERCEL_ORG_ID` / `VERCEL_PROJECT_ID` (see the rest of that file).

`GCP_SA_KEY`, `VERCEL_TOKEN`, `VERCEL_ORG_ID`, and `VERCEL_PROJECT_ID` are GitHub Actions secrets. They are not stored in the repo. A push that changes `backend/**` or `frontend/**` will start these workflows.
