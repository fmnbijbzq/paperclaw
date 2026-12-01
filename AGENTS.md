# AGENTS.md — Paperclaw

Instructions for any coding agent working in this repository. This file is the
agent-facing counterpart of `CLAUDE.md` (which is Claude Code-specific).
Qodo reads this file as part of its Review Standards. Keep it short, keep it
true to the code, and change it when the code changes.

## What Paperclaw is

Paperclaw is an AI vision paper crawler + content pipeline + dashboard.

- It collects papers from **arXiv, OpenReview, and CVF**, stores them in a
  local database, generates structured insights per paper, composes
  platform-specific editorial drafts, and sends **Feishu** notifications.
- A **Next.js 15 dashboard** fronts a **FastAPI** server for browsing papers,
  editorial drafts, pipeline status, and export records.

**Core principle: "Grab all, store first, notify only new."**
The crawler is idempotent. Storage success is independent of notification
success. A failed Feishu send never rolls back a database upsert.

## Architecture — four surfaces, each able to run independently

| Surface | Command | Notes |
|---|---|---|
| Crawl + summarize | `python run_once.py` (cron: daily 08:00) | fetch → normalize → upsert → summarize |
| Notify | `python run_notify_once.py` (cron: every 10 min) | select unnotified → send one combined Feishu message → record |
| API server | `uvicorn app.api.app:create_app --factory --reload` | FastAPI on http://localhost:8000, in-process `PipelineTaskRunner` |
| Dashboard | `cd frontend && npm run dev` | Next.js 15 on http://localhost:3000 |

### Module layout

| Path | Role |
|---|---|
| `app/pipeline.py` | Crawl orchestration: fetch → normalize → upsert → summarize. Records a `CrawlRun` per source and a `SummarizationRun` per pipeline run. |
| `app/notification_pipeline.py` | Selects unnotified papers, sends one combined Feishu message per cycle. Each attempt is persisted in `notifications`. |
| `app/sources/{arxiv,openreview,cvf}.py` | Adapters extending `BaseSource`; each `fetch()` returns `list[PaperRecord]`. |
| `app/normalizer.py` | Builds `dedup_key` (hashed title + first_author + year) for cross-source soft matching. Papers from different sources are **never merged**. |
| `app/storage.py` | All database operations via SQLAlchemy. Single `Database` class. |
| `app/models.py` | ORM models. Tables: `papers`, `paper_versions`, `paper_insights`, `editorial_drafts`, `export_records`, `destination_records`, `crawl_runs`, `summarization_runs`, `editorial_runs`, `pipeline_tasks`, `notifications`, `paper_fetch_failures`. |
| `app/summarization/service.py` | Generates `PaperInsight` (short/long summary, novelty, limitations, applications). |
| `app/enrichment/{chunker,extractor}.py` | PDF text chunking and content extraction used by summarization. |
| `app/editorial/{composer,pipeline}.py` | Renders Jinja2 templates (`templates/{bilibili,xiaohongshu,douyin}.md.j2`) into `outputs/editorial/YYYY-MM-DD/` and inserts `EditorialDraft` rows. |
| `app/publish/{base,bilibili,xiaohongshu,douyin,exporter}.py` | Per-platform publish adapters and the `outputs/exported/` exporter. |
| `app/notifiers/feishu_bot.py` | Feishu webhook client; HMAC-signs when `FEISHU_BOT_SECRET` is set. |
| `app/tasks/pipeline_tasks.py` | `PipelineTaskRunner`: queue + worker thread, crawl → editorial → notify against a single `PipelineTask` row. Started/stopped via the FastAPI lifespan. |
| `app/api/app.py` | `create_app(...)` factory. Wires DB, editorial root, starts the task runner. |
| `app/api/routes/{papers,drafts,destinations,notifications,pipeline}.py` | REST endpoints; all responses use the `create_envelope(...)` shape. |
| `frontend/lib/data-sources/{http,demo}/` | Frontend swaps live HTTP vs demo data from `NEXT_PUBLIC_API_BASE_URL` / `PAPERCLAW_DATA_SOURCE`. With no API URL, the dashboard runs entirely on demo data. |

### Database rules

- `papers` has a `(source, source_paper_id)` unique constraint.
- `paper_versions` is appended whenever upsert detects field changes.
- `paper_insights` is 1:1 with `papers`.
- `editorial_drafts` is 1:(paper_id, platform); statuses
  `generated → approved/rejected → exported`, with reviewer/approver fields.
- `pipeline_tasks` tracks dashboard-triggered runs:
  `queued → crawl → editorial → notify → done | failed`, with
  `progress_current/progress_total`.
- `notifications` is append-only. A paper is "pending" if it has no
  `success=True` row for a given destination. Failed sends stay retryable.

## Setup and verification commands

The Makefile assumes a conda env named `paperclaw` and uses `uv` underneath.
Use `make` targets when available; raw equivalents are shown for non-conda
setups.

```bash
make env              # create conda env from environment.yml
make sync             # uv sync --extra dev
make test             # pytest -q (backend, all tests)
make test-all         # pytest tests/ -q
make run              # python run_once.py — crawl + summarize
make notify           # python run_notify_once.py — send pending notifications
make dev              # ./scripts/start-dev.sh (backend + frontend)
make smoke            # scripts/send_test_feishu_message.py — webhook sanity check

# Without conda:
uv sync --extra dev
pytest tests/ -q
pytest tests/test_pipeline.py -q
pytest -q -m integration   # live network tests, skipped by default

# Frontend:
cd frontend && npm install && npm run dev    # http://localhost:3000
cd frontend && npm run lint                  # eslint . --max-warnings=0
cd frontend && npm run test                  # node --experimental-strip-types --test tests/**/*.test.ts
cd frontend && npm run build                 # next build
```

Backend needs Python >= 3.12. Frontend needs Node >= 18.

## Configuration

Copy `.env.example` to `.env`. Never commit `.env`, `data/papers.db`,
or anything under `outputs/`.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | SQLite path, e.g. `sqlite:///data/papers.db` (required) |
| `FEISHU_BOT_WEBHOOK` | Feishu webhook URL (notifier disabled when empty) |
| `FEISHU_BOT_SECRET` | If set, notifier adds `timestamp` + HMAC `sign` |
| `MAX_NOTIFY_ITEMS` | Cap on papers per combined Feishu message (default 10) |
| `PIPELINE_TASK_TIMEOUT_SECONDS` | Hard timeout for a dashboard-triggered pipeline task (default 1800) |
| `PAPER_FETCH_MAX_RETRY_PER_RUN` | Per-source cap on queued-failure retries per run (default 50) |
| `PAPER_FETCH_MAX_RETRY_ATTEMPTS` | After this many consecutive failures, a paper stays in `paper_fetch_failures` for human inspection (default 5) |
| `LOG_LEVEL`, `TIMEZONE` | Default `INFO`, `Asia/Shanghai` |

`config/sources.yaml` has three top-level keys: `arxiv`, `openreview`, `cvf`.
Each has `enabled`, `lookback_days`, and source-specific knobs
(`categories` / `venues` / `conferences`+`year`+`max_results`).
Disabled sources are skipped; one source failing does not block others.

Frontend env (`frontend/.env.local`):
`NEXT_PUBLIC_API_BASE_URL=http://localhost:8000` and the matching
`PAPERCLAW_API_BASE_URL` + `PAPERCLAW_DATA_SOURCE=http`.

## Project rules — read before changing code

These are the 5 rules that matter most. Each has a scope and a reason.

1. **Reproduce the bug, then choose a fix.**
   Scope: every bug fix, backend and frontend.
   Reason: Paperclaw's failures are usually in one source, one paper, or one
   notification — not everywhere. Reproduce through the actual user path
   (a `run_once.py` run, a dashboard action, or a failing `pytest` case),
   fix, then verify through the same path. A fix with no reproduction is
   not a fix.

2. **Never merge with failing tests or lint.**
   Scope: every PR.
   Reason: there is no CI safety net yet — the PR itself is the gate.
   Backend: `pytest tests/ -q` must pass. Frontend: `npm run lint`
   (zero warnings), `npm run test`, and `npm run build` must pass.
   Integration tests (`-m integration`) are skipped by default; do not
   run live Feishu tests without a test webhook.

3. **Do not break the envelope, the dedup rule, or the notification rule.**
   Scope: `app/api/routes/*`, `app/normalizer.py`, `app/notification_pipeline.py`, `app/pipeline.py`.
   Reason: all API responses use `create_envelope(...)`; the dashboard and
   its contract tests depend on that shape. `dedup_key` is for soft
   matching only — papers from different sources are never merged.
   `notifications` is append-only; a failed send never rolls back an
   upsert. If a change touches any of these three, it needs a test that
   proves the invariant still holds.

4. **Write endpoints are fail-closed; never weaken auth to make a test pass.**
   Scope: `app/api/*`, `frontend/` write actions.
   Reason: when `API_KEY` is empty, write endpoints (`POST/PATCH/DELETE`)
   return HTTP 503 and read endpoints stay public. Frontend write actions
   are client-side direct fetch by convention and must send the matching
   key; error mapping is 401/403 → "未授权", 404 → "未找到论文",
   503 → "服务端未配置 API_KEY". Never put a real key, webhook URL, or
   secret in code, tests, or a PR description.

5. **Respect the single-worker pipeline runner.**
   Scope: `app/tasks/pipeline_tasks.py`, `app/api/app.py`, deployment docs.
   Reason: the runner is an in-process daemon thread with an in-memory
   queue. Running uvicorn with `--workers 2+` is unsupported — each
   process would have its own queue. Cancellation is cooperative
   (`queued` → `cancelled` directly; `running` → `cancelling`, finalised
   by the worker at the next checkpoint). The worker also enforces the
   absolute `PIPELINE_TASK_TIMEOUT_SECONDS` deadline. Do not "fix" this
   by adding workers; if the queue needs to scale, say so in the PR
   instead of silently changing the model.

## Error handling — the patterns already in the code

- **Per source, then per paper.** Each source gets its own `CrawlRun`.
  A source that fails to fetch is recorded as `failed` and the loop
  continues. Within a successful fetch, each paper is processed in its
  own `try/except`: a bad record goes into `paper_fetch_failures`
  (one row per `(source, source_paper_id)`, `attempts` increments on
  repeat) instead of aborting the source. The next run replays up to
  `PAPER_FETCH_MAX_RETRY_PER_RUN` queued papers per source before the
  new fetch; after `PAPER_FETCH_MAX_RETRY_ATTEMPTS` consecutive failures
  the row is left for human inspection.
- **Two cron entries, not one.** `run_once.py` (08:00 daily) crawls and
  summarizes; `run_notify_once.py` (every 10 min) drains the unnotified
  queue, so failed sends can be retried in the next cycle.
- **Restart recovery.** On start, the runner marks any `status='running'`
  task as `failed` ("orphaned by process restart") and re-enqueues any
  `status='queued'` task. Each running row carries a `worker_id` and is
  acquired via an atomic `claim_pipeline_task`.

## What not to touch

- `data/papers.db` and anything under `outputs/` (generated content).
- `.env` — use `.env.example` as the template.
- `config/sources.yaml` defaults — change them in a PR with a reason,
  not silently, because they change what gets crawled and notified.
- Do not add dependencies without a reason in the PR description, and
  do not upgrade Next.js / React / FastAPI major versions in a factory
  PR — that is a separate change.

## Qodo review — how to respond

- Qodo reviews every PR in the selected repositories. Address every
  **High** and **Medium** finding: fix it and verify with the same path
  as rule 1, or explain in the PR why it does not apply to Paperclaw.
- **Low** findings are a human decision. **Blocked** means stop and
  escalate to the maintainer (Elon) — do not merge around it.
- If Qodo flags something in `app/sources/*`, `app/summarization/*`,
  or `app/editorial/*`, check the per-paper `try/except` and the
  `paper_fetch_failures` path first — that is where most real bugs in
  this codebase live.
