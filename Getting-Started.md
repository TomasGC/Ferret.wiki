# Getting Started

## Backend (Python)

Requires Python 3.13 and Docker (for local Postgres).

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate        # Windows; source .venv/bin/activate on Linux/macOS
pip install -r requirements.txt

cp .env.example .env          # then edit DATABASE_URL/JWT_SECRET if needed

docker compose -f docker-compose.dev.yml up -d   # local Postgres

uvicorn app.main:app --reload  # API at http://localhost:8000
```

Run tests: `pytest` (from `backend/`).

## Android app (Kotlin)

Requires Android Studio (bundles Gradle + JDK).

1. Open the `app/` folder as a project in Android Studio.
2. On first open, Android Studio detects the incomplete Gradle wrapper and generates it automatically — no manual step needed.
3. Run the app on an emulator or device (minSdk 26).

## Production

- **API**: deployed to Azure App Service (Free tier F1).
- **Database**: [Neon](https://neon.tech) Postgres, free tier.
- **Scraper**: runs daily via a GitHub Actions scheduled workflow (`.github/workflows/daily-scrape.yml`), no server to manage.

See [Architecture](Architecture) for how these fit together, and [Roadmap](Roadmap) for what's built vs. planned.
