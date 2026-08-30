# Roadmap

## V1 — In progress

Company browser + follow/unfollow, per-user filter criteria, offers feed sourced from a daily scraper (Greenhouse, Lever, Workday). See [Architecture](Architecture) for the full design.

## V2 — folded into V1

Originally "add an internal database (sqlite or similar)". Once V1 needed a shared multi-user backend, a proper database (Postgres via Neon) became part of V1 from the start rather than a later addition.

## V3 — Bulk company/criteria updates

Update the shared company catalog or your own criteria via CSV or JSON import, instead of one at a time through the app.

## V4 — Additional search engines

Bring in more sources beyond direct ATS APIs: Welcome to the Jungle, LinkedIn, job.makesense, and others. These don't expose the same clean JSON APIs as Greenhouse/Lever, so this phase likely needs HTML scraping or authenticated APIs — revisit the scraper design once the specific targets are picked.

## V5 — Save offers

Bookmark/save offers you're interested in, separate from just seeing them in the feed.

## V6 — Apply through the app

Apply to an offer directly from Ferret, and track which offers you've applied to and their status.

## V7 — Notifications

Push notifications when a new offer matches your criteria for a company you follow. The backend already has the data shape for this (daily scrape + per-user criteria) — this phase is mostly about delivery (push service) and not re-notifying on offers you've already seen.
