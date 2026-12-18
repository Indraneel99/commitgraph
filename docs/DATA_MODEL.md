# DATA_MODEL.md

Postgres schema as created by `backend/migrations/001` through `012`. Later migrations only add columns or delete duplicate rows. They do not rename the core tables.

The dashboard never reads commitments by a `user_id` on `commitments`. It joins `evidence_links` → `normalized_items` → `accounts` and filters `accounts.user_id`. Keep that join when you add a user-facing query.

## Identity

### `users`

App login. `email` is unique. `password_hash` is null for Google-only users. `auth_provider` is `email` or `google`.

### `accounts`

A connected mailbox or calendar. `provider` is `gmail`, `outlook`, or `gcal`. `user_id` (added in `002`) references `users` and is `ON DELETE CASCADE`. OAuth tokens are `access_token_encrypted` and `refresh_token_encrypted`. `sync_status` is `active`, `degraded`, `disconnected`, or `error`. `history_id` and `watch_expiry` support Gmail push.

## Mail and calendar items

### `source_items`

One raw provider payload. Unique on `(account_id, provider, provider_id)` and on `idempotency_key`. `provider_data` is JSONB. Deleting an account cascades here.

### `normalized_items`

The worker's cleaned view of a source item. `item_type` is `email` or `calendar_event`. Email columns: `subject`, `body_text`, `body_html`, `sender_email`, `sender_name`, `recipients`, `thread_id`, `in_reply_to`, `sent_at`, `received_at`. Calendar columns: `event_start`, `event_end`, `attendees`, `location`. `processing_status` defaults to `pending`.

### `persons`

A human merged by email. `email_addresses` is `TEXT[]` with a GIN index. `is_self` is true when the address belongs to a connected account. Persons are shared rows, not per-user. Deleting a person that still owns commitments is `ON DELETE RESTRICT` from `commitments.owner_person_id`.

## Commitments

### `commitments`

| Column | Notes |
| --- | --- |
| `owner_person_id` | Who made the promise. Required. |
| `target_person_id` | Who it is directed at. Nullable. |
| `direction` | `outbound` or `inbound` from the account owner's view |
| `summary`, `raw_text` | Model summary and the verbatim source span |
| `commitment_type` | `deliverable`, `follow_up`, `response_needed`, `meeting_prep`, `review`, `decision`, `other` |
| `status` | `detected`, `confirmed`, `in_progress`, `completed`, `overdue`, `abandoned`, `delegated` |
| `confidence_score` | 0–1 from extraction |
| `due_date`, `due_date_confidence` | Optional |
| `priority` | Integer, default 0. Added in `003`. The UI reorders with this. |
| `calendar_event_id`, `calendar_event_link` | Added in `004` and `005`. Set when the user pushes the commitment onto Google Calendar. |

### `evidence_links`

A commitment's proof. `evidence_type` is `origin`, `update`, `completion_signal`, `calendar_link`, or `follow_up`. `extracted_snippet` is the supporting text. Migrations `009` and `011` delete duplicate links for the same commitment and normalized item. New code should check for an existing link before insert. The store node already does this.

### `review_queue`

Low-confidence commitments waiting on the user. `status` is `pending`, `reviewed`, or `dismissed`. `reason`, `suggested_action`, and `user_decision` record why it was queued and what the user chose. Migration `010` collapses duplicate pending rows per commitment.

## Job applications

### `job_applications`

Scoped by `user_id`. `status` is `applied`, `assessment`, `interview`, `rejected`, `offer`, `withdrawn`, or `closed`. `source_normalized_item_id` and `source_thread_id` point at the mail that created or updated it. `deleted_at` (migration `012`) is a soft delete. List queries must exclude rows where `deleted_at` is not null.

### `job_application_events`

History for one application. `event_type` is `detected`, `status_change`, or `note`. Unique on `(job_application_id, normalized_item_id, event_type, summary)`.

## Briefs

### `daily_brief_runs`

One generated brief. `brief_type` is `morning` or `night`. `brief_date` is a date. `summary_markdown` is the body. `stats_json` is JSONB. Optional `account_id` when the brief was filtered to one mailbox.

### `daily_brief_items`

Sections inside a run. `section`, `title`, `body`, `item_kind`, `order_index`. Optional links to a commitment, a job application, or a normalized item.

### `brief_delivery_preferences`

One row per user (`user_id` unique). `channel` is `email` or `sms`. `destination` is the address or number. `timezone` defaults to `America/Denver`. Morning defaults on at 08:00. Night defaults off at 20:00. `sender_account_id` is the mailbox used to send email.

### `brief_delivery_runs`

One send attempt. Unique on `(user_id, channel, brief_type, brief_date)`, so a second send the same day for the same channel and type conflicts unless the caller handles the existing row. `status` is `pending`, `sent`, `failed`, or `skipped`.

## Relationship sketch

```text
users
  ├── accounts
  │     └── source_items
  │           └── normalized_items
  │                 └── evidence_links ── commitments ── persons
  │                                    └── review_queue
  ├── job_applications ── job_application_events
  ├── daily_brief_runs ── daily_brief_items
  └── brief_delivery_preferences
        └── brief_delivery_runs
```

Commitments attach to a user only through evidence that points at that user's `normalized_items`. A commitment with no evidence link is invisible to the dashboard join.
