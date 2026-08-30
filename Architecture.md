# Architecture

```
Android app (Kotlin)  --HTTPS/JWT-->  FastAPI (Azure App Service F1)  <--reads/writes-->  Postgres (Neon, free tier)
                                              ^
GitHub Actions (daily cron) --scrapes Greenhouse/Lever/Workday--> writes offers into same Postgres DB
```

The backend is the only thing that touches the database. The GitHub Actions workflow and the FastAPI app live in the same repo and share the same Python scraper/filter modules — no duplicated logic between the cron job and the API.

## Data model (Postgres tables)

- `users`: `id`, `email` (unique), `password_hash` (bcrypt), `created_at`
- `domains` (shared catalog): `id`, `name` (unique)
- `companies` (shared catalog): `id`, `name`, `site`, `ats_platform` (`greenhouse` / `lever` / `workday` / `none`), `ats_token`
- `company_domains` (junction, many-to-many `companies` ↔ `domains`)
- `follows` (junction, many-to-many `users` ↔ `companies`) — the companies a user follows
- `criteria` (one row per user): `allowed_job_names`, `forbidden_languages`
- `criteria_forbidden_domains` (junction, many-to-many `criteria` ↔ `domains`)
- `offers` (shared, written by the scraper): `company_id`, `title`, `description`, `url`, `posted_at`, `scraped_at` — unique on `(company_id, url)` so re-scraping never creates duplicates

A user's feed = `offers` joined through `follows`, filtered at read time by that user's own `criteria` row. Changing your criteria never requires re-scraping.

## Scraper

Runs once a day via GitHub Actions. One module per ATS platform:

- **Greenhouse** and **Lever** expose plain public JSON APIs — straightforward to poll.
- **Workday** has no single stable public endpoint; each company's internal API path is discovered per-tenant.

Only companies that at least one user follows get scraped — the rest of the catalog is browse-only (shown with a link to their career page).

## API

FastAPI, JWT-authenticated except `/auth/register` and `/auth/login`:

- `GET /companies` — catalog + domains
- `GET/POST/DELETE /me/follows`
- `GET/PUT /me/criteria`
- `GET /me/offers` — your personalized feed

## Hosting — $0/month

| Piece | Where | Why free |
|---|---|---|
| API | Azure App Service, Free tier (F1) | Always-free Azure tier |
| Database | Neon Postgres, free tier | ~0.5GB, auto-suspends when idle, wakes automatically |
| Scraper | GitHub Actions, daily cron | A few minutes/day, nowhere near the free minute allowance |

## Roadmap

See [Roadmap](Roadmap) for the full V1–V7 breakdown.
