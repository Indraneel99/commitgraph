# PROGRESS.md

Status of this working tree as of 2026-12-18. This file records what the code does, not a roadmap. When you finish or discover a gap, edit the matching section instead of appending a diary.

## What is implemented

- Email/password signup and login, Google sign-in, and JWT Bearer auth.
- Google OAuth mailbox connect (Gmail read, Calendar read, Gmail send) and Microsoft OAuth mailbox connect.
- Gmail Pub/Sub webhook and Outlook webhook, Redis streams, normalizer worker, extractor worker.
- LangGraph commitment pipeline: extract, resolve person, reconcile duplicates, store, review queue under the confidence threshold.
- Job-application extraction on the same normalized item, with soft delete (`deleted_at`).
- Dashboard API for commitments (list, detail, patch, reorder, search, merge), review queue, timeline, people, accounts, stats, weekly digest.
- Create and delete a Google Calendar event for a confirmed or in-progress commitment.
- Daily briefs (generate, list, latest) and delivery preferences (email or SMS) driven by the scheduler.
- Next.js screens for dashboard, commitments, review, timeline, people, calendar, briefs, digest, applications, settings, login, and OAuth callback.
- SQL migrations `001` through `012`.
- Docker Compose for Postgres, Redis, API, both workers, scheduler, frontend, and an optional ngrok profile.
- GitHub Actions for backend Ruff/compile, frontend lint/build, Cloud Run deploy, and Vercel deploy.

There is no test suite in the tree.

## Known gaps

These are mismatches an agent will hit if it trusts filenames or the frontend client alone.

1. **Send-mail and admin routes are not mounted.** `backend/app/main.py` imports `app.routes.api` three times, including under the names `gmail_send_router` and `admin_router`. `backend/app/routes/gmail_send.py` (`POST /api/email/send`) and `backend/app/routes/admin.py` (`POST /admin/reprocess/normalized-item` and `/admin/reprocess/account`) are never included. The UI calls `api.sendEmail`, which posts to `/api/email/send`.

2. **Calendar list and sync URLs do not match.** `frontend/src/lib/api.ts` calls `GET /api/calendar/events` and `POST /api/calendar/sync`. The backend calendar sync route is `POST /gcal/sync` in `backend/app/routes/gcal_sync.py`. There is no `/api/calendar/events` handler. Creating or deleting an event on a commitment (`/api/commitments/{id}/calendar-event`) is mounted and is a different feature.

3. **Logout endpoint is missing.** `api.logout` posts to `/auth/logout`. `backend/app/routes/auth_user.py` has signup, login, google-login, `GET /auth/me`, and `DELETE /auth/me`. It has no logout route. The client can still clear `localStorage` on its own.

4. **`backend/.env.example` ends with a stray Markdown fence** (` ``` `). It is not valid as a raw env file until that line is removed. Some keys in the example (`DATABASE_URL_SYNC`, `TOKEN_ENCRYPTION_KEY`, `LITELLM_DAILY_BUDGET_USD`, `GOOGLE_AI_API_KEY`) are not fields on `Settings`. Extra env vars are ignored (`extra="ignore"`). The settings the process actually requires are in `backend/app/core/config.py`.

5. **`.gitignore` has a smashed pattern** on the line `.ruff_cachebackend/evaluation/`. `backend/evaluation/` and `.ruff_cache` are also ignored on the following lines, so the smashed line is unused.

6. **Workers are not in the Cloud Run workflow.** `.github/workflows/deploy-backend.yml` deploys the API service only. Normalizer, extractor, and scheduler need their own runtime or the pipeline and brief sender will not run in production.

7. **Compose applies migrations only on a new Postgres volume.** Files `001`–`012` are mounted into `docker-entrypoint-initdb.d`. A volume that already exists will not re-run them.

## Verification not done in this snapshot

The harness was written by reading the code. The app was not booted, and the UI was not clicked, as part of adding these docs. Do not mark a gap fixed in this file until the route is mounted and the calling screen has been exercised.
