# ReachInbox Scheduler (Flask + AI)

An email outreach scheduler built with **Python Flask**, **HTML / CSS / vanilla JavaScript** and **LLM features** (Anthropic Claude).
Upload a leads file, schedule thousands of emails with delays and hourly limits, watch them send live, get Slack alerts, and use AI to write and check your emails.

## Features

| Area | What you get |
|---|---|
| Scheduling | Bulk schedule with start time, delay between emails and hourly limit per sender |
| Rate limiting | Hourly limit planned at schedule time **and** enforced at send time; overflow moves to the next hour, never dropped |
| Reliability | State in SQLite, restart-safe, atomic claims (no double sends), 3 retries with exponential backoff |
| Sending | Multiple Ethereal sender inboxes (free fake SMTP) with a **Preview** link per email; offline mock fallback |
| Personalisation | `{{name}}`, `{{first_name}}`, `{{email}}` merged per lead (uses a `name` column in your CSV) |
| AI | Draft emails, subject ideas, spam/deliverability check, queue insights |
| Alerts | Slack message when a sender reaches its hourly limit (webhook paste or OAuth) |
| Dashboard | Google login, Scheduled/Sent tabs, search, paging, live stats, sender usage bars, dark mode |

## Quick start

Requires **Python 3.10+**. No database server, Redis or Docker needed.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # Windows: copy .env.example .env
python app.py
```

Open **http://localhost:5000**, click **Dev login**, then **Compose new email** and upload `sample-leads.csv`.

## Optional setup

**AI (Claude).** Add `ANTHROPIC_API_KEY=...` to `.env` and restart. Change the model with `ANTHROPIC_MODEL`. Without a key, the AI buttons still work using simple built-in rules and are labelled "basic mode".

**Google login.** Google Cloud Console > APIs & Services > Credentials > Create OAuth client ID (Web application).
Redirect URI: `http://localhost:5000/api/auth/google/callback`. Add your account as a test user, then set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`. Use `localhost` (not an IP address) in Chrome.

**Slack alerts.** Easiest: click **Paste webhook** in the header and paste an incoming-webhook URL (api.slack.com/apps > Incoming Webhooks). For the OAuth button, create a Slack app with scope `incoming-webhook`, redirect URL `http://localhost:5000/api/slack/callback`, and set `SLACK_CLIENT_ID` / `SLACK_CLIENT_SECRET`.

**Ethereal senders.** Nothing to configure. On first boot the app creates `SENDER_COUNT` accounts at ethereal.email. Open an email's **Preview** link to see it. With no internet, mock senders are used and the preview opens a local page.

## Configuration (`.env`)

| Variable | Purpose | Default |
|---|---|---|
| `SECRET_KEY` | Signs session cookies. Set a long random value | random per boot |
| `PORT`, `BASE_URL` | Server port and public URL (used in OAuth redirects) | `5000`, `http://localhost:5000` |
| `DB_PATH` | SQLite file | `scheduler.db` |
| `ROLE` | `all`, `api` or `worker` | `all` |
| `DEV_LOGIN` | Local-only login button (ignored if `APP_ENV=production`) | `true` in `.env.example` |
| `GOOGLE_CLIENT_ID/SECRET` | Google OAuth | empty |
| `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL` | LLM features | empty, `claude-sonnet-5-5` |
| `SENDER_COUNT` | Sender inboxes to create | `3` |
| `SMTP_MODE` | `auto` (Ethereal, mock if offline), `ethereal`, `mock` | `auto` |
| `WORKER_CONCURRENCY` | Parallel sends | `5` |
| `MIN_DELAY_BETWEEN_EMAILS_MS` | Minimum gap between any two sends | `2000` |
| `MAX_EMAILS_PER_HOUR_PER_SENDER` | Hard hourly cap per sender | `100` |
| `SLACK_CLIENT_ID/SECRET` | Slack OAuth button | empty |

## How it works

```
Browser (HTML/CSS/JS)  ->  Flask API  ->  SQLite (source of truth)
                                              ^
              worker threads (sleep until next due email, no cron)
                                              |
                                  SMTP (Ethereal)  ->  Slack alert
```

1. **Planning.** `POST /api/emails/schedule` gives every email a send time that already respects `min(form limit, MAX_EMAILS_PER_HOUR_PER_SENDER)`. Each email goes to the sender that can send it soonest; overflow lands in later hour windows. Order is kept.
2. **Sending.** Worker threads claim one due row atomically (`BEGIN IMMEDIATE`), take a slot from the sender's hourly counter, wait for the global minimum delay, send, and mark it `sent`.
3. **Limit reached.** If a counter is full (other batches, clock drift), the email is moved to the next hour window. One Slack alert is posted per sender per window.
4. **Failures.** A failed send releases its hourly slot and retries after 5 s, 10 s, then is marked `failed` with the error text.
5. **Restarts.** Nothing lives only in memory. After a restart, due rows send on time; rows stuck in `processing` for 5+ minutes are re-claimed.

## AI features

| Where | What it does |
|---|---|
| Compose > Write it with AI | One-line goal + tone -> subject and body using `{{name}}` |
| Compose > Subject ideas | 5 subject variants, click to apply |
| Compose > Check deliverability | Spam risk 0-100, issues, fixes, better subject |
| Dashboard > Analyze my queue | Plain-language status and recommendations from your live queue |

AI calls are limited to 20 per minute per user, inputs are length-capped, and model output is inserted as plain text only.

## API

| Method | Path | Notes |
|---|---|---|
| GET | `/api/auth/config` `/api/auth/dev` `/api/auth/google` `/api/auth/me` | login |
| POST | `/api/auth/logout` | |
| POST | `/api/emails/schedule` | `{subject, body, recipients: [email or {email,name}], startTime?, delaySeconds, hourlyLimit?}` |
| GET | `/api/emails?status=scheduled\|sent&q=&limit=&offset=` | list / search |
| GET | `/api/stats` | queue counts, sender usage, worker settings |
| GET | `/api/slack/status` | |
| POST | `/api/slack/webhook` `/api/slack/test` | |
| DELETE | `/api/slack` | |
| POST | `/api/ai/draft` `/api/ai/subjects` `/api/ai/spam-check` `/api/ai/insights` | |

Every non-GET request must send `X-Requested-With: fetch` (CSRF guard; the bundled JS does this).

## Project structure

```
app.py          Flask app, routes, auth, startup
config.py       Environment settings
db.py           SQLite helpers and schema
scheduler.py    Plans send times and hourly windows
worker.py       Background sender threads, retries, Slack alerts
ratelimit.py    Atomic per-sender hourly counters
mailer.py       Sender accounts, SMTP delivery, merge fields
slack.py        Slack webhook posting
ai.py           LLM features with heuristic fallbacks
templates/      login, dashboard, local preview pages
static/         css/style.css, js/app.js, js/login.js
tests/          test_flow.py end-to-end checks
scripts/        loadtest.py
sample-leads.csv
```

## Tests and load test

```bash
python tests/test_flow.py            # end-to-end, mock SMTP, no internet needed
python scripts/loadtest.py 1000 5    # app running + DEV_LOGIN=true: 1000 emails, 5 per hour per sender
```

## Demo script (5 minutes)

1. Dev login, connect Slack (paste webhook), **Send test**.
2. Compose with **Write it with AI**, run **Check deliverability**, upload `sample-leads.csv`, delay 1 s, hourly limit 2. Part sends now, the rest shows next-hour times; show the Slack alert and usage bars.
3. **Restart test:** schedule 3 emails 1-2 minutes ahead, stop the app, start it again. They still send on time, once.
4. Run the load test and watch the Delayed count and spread of times.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Login page says backend not reachable | Run `python app.py` and read its terminal |
| "Google sign-in is not configured" | Set Google keys in `.env`, or use `DEV_LOGIN=true` |
| `redirect_uri_mismatch` | Redirect URI must be exactly `http://localhost:5000/api/auth/google/callback` |
| Emails stay `scheduled` | Worker not running (`ROLE=api`), or the start time/hourly window is in the future |
| Sender mode shows `mock` | Ethereal was unreachable on first boot. Delete `scheduler.db` and restart with internet, or set `SMTP_MODE=ethereal` |
| AI shows "basic mode" | `ANTHROPIC_API_KEY` missing or invalid; hover the tag for the reason |
| Slack alert not received | Check the webhook with **Send test**; a revoked webhook is removed automatically |

## Trade-offs

- SQLite replaces Postgres + Redis + BullMQ; search is SQL `LIKE` instead of Elasticsearch. Fine for one machine, not for a multi-server cluster.
- Hourly windows are fixed, not sliding, so a burst across a window boundary is possible.
- The minimum-delay gate is per process. With separate `api` and `worker` processes, claims and hourly counters stay correct (they live in the DB) but each process applies the gap on its own.
- A crash between SMTP acceptance and the DB update could resend after 5 minutes. Harmless with Ethereal; use idempotency keys with a real provider.
- Never enable `DEV_LOGIN` in production; set `APP_ENV=production` and a real `SECRET_KEY`.
