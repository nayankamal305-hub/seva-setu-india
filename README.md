# Seva Setu India

**Live:** https://sevasetu-india.onrender.com (Render free tier — sleeps when idle, first load can take ~30 s)

A free citizen-assistance platform for India, in 8 languages. Seva Setu helps people
find government schemes they qualify for, see the latest government job listings,
file and track civic complaints, and get step-by-step help with applications —
in simple words, on a low-end phone.

**Seva Setu is a private, independent assistance service. It is not run by the
government and is not affiliated with any government body.**

## What it does

- **Scheme discovery** — browses the full MyScheme dataset (4,700+ central and state
  schemes) with search, voice input, eligibility hints and state-wise picks
  ("top schemes for your state": 6 state + 6 central cards with official links).
- **Government jobs feed** — latest recruitments, results and admit cards with
  education-level filters (10th / 12th / ITI / Diploma / Graduate), refreshed by a
  GitHub Actions job every 30 minutes and committed to `data/jobs.json`.
- **Civic complaints** — file a complaint with photo and location, track it, get
  status updates. AI-assisted drafting (Gemini/Groq, optional) with a rule-based
  fallback that always works.
- **Certificates and applications** — guided flows that show required documents,
  fees and the official portal link; WhatsApp free-apply help on every scheme and job.
- **Citizen accounts** — email/phone + password login (scrypt) with OTP signup and
  reset, rate-limited.
- **Operator and admin consoles** (`/op`, `/admin`) — staff work queue with
  assignment, applications overview with masked contacts, catalog management,
  audit log.
- **Fully bilingual UI** (Hindi default, English + 6 more), dark mode, works at 360 px.

## Screenshots

| Landing (light) | Landing (dark) | State picker |
| --- | --- | --- |
| ![Landing, light mode](docs/screenshots/landing-light.png) | ![Landing, dark mode](docs/screenshots/landing-dark.png) | ![State-wise schemes](docs/screenshots/state-picker-dark.png) |

## Tech stack

- Python 3 standard-library HTTP server (`app/server.py`), no framework
- SQLite by default; PostgreSQL (Neon) when `DATABASE_URL` is set — same code path
- Vanilla JS/CSS frontend in `app/static/`, no build step
- Photos on local disk or S3-compatible storage
- GitHub Actions: jobs feed refresh (`.github/workflows/jobs.yml`), CI tests
- Dockerfile + `render.yaml` for Render deployment

## Run locally

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt   # only needed for Postgres (psycopg2)
cp .env.example .env               # fill in what you use; everything has a safe default
python3 app/server.py              # serves on PORT (default 8080)
```

Run the tests:

```bash
python3 -m unittest discover -s tests
```

## Environment variables

Names only — see `.env.example` for the full commented list. Nothing is required
for a local run; unset integrations stay in sandbox/guided mode.

- Core: `PORT`, `JANSEVA_ADMIN_TOKEN`, `JANSEVA_DB`, `JANSEVA_UPLOADS`,
  `JANSEVA_REQUIRE_OTP`, `JANSEVA_DEV_OTP` (dev only, never in production)
- Database/storage: `DATABASE_URL`, `TRUST_PROXY`, `S3_ENDPOINT`, `S3_BUCKET`,
  `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`
- Optional integrations: `GEMINI_API_KEY`, `GROQ_API_KEY`, `WA_NUMBER`,
  `WA_VERIFY_TOKEN`, `WA_APP_SECRET`, `BREVO_API_KEY` / `RESEND_API_KEY` or
  `SMTP_*`, `IMAP_USER` / `IMAP_PASS`, `SWACHHATA_*`

## Deploy on Render

1. Create a Web Service from this repo (or use `render.yaml`).
2. Build: `pip install -r requirements.txt`. Start: `python3 app/server.py`.
3. Set env vars from the list above (at minimum `JANSEVA_ADMIN_TOKEN`;
   `DATABASE_URL` for persistence across deploys).
4. The jobs feed refreshes via the GitHub Actions workflow in this repo —
   it needs no Render changes.

## Honest status

- No live government credentials are wired in. Records are labelled
  `live`, `sandbox` or `guided`; sandbox references come from a local mock and
  are never official acknowledgements.
- Nothing is submitted to any government system by this code. Official links
  always point to the real portals, where the citizen applies themselves.
- Scheme and job data come from public sources (MyScheme, FreeJobAlert) and are
  refreshed on a schedule; always confirm details on the official site.

## License

MIT — see [LICENSE](LICENSE).
