# Setup

`docker-compose.yml` and all three helper scripts (`scripts/seed_db.sh`, `reset_db.sh`, `run_pipeline.sh`) are currently empty, so there's no one-command way to get this running yet. Here's the manual path until those exist.

## 1. Clone and install

```bash
git clone https://github.com/Banelenelson02/sa-grocery-intelligence.git
cd sa-grocery-intelligence
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

## 2. Environment variables

Copy the example env file and fill in real values:

```bash
cp .env.example .env
```

`.env.example` expects:
- `DATABASE_URL` — a Postgres connection string
- `OPE_API_KEY` — Open Price Engine API key
- `AIRFLOW__CORE__EXECUTOR`, `AIRFLOW__DATABASE__SQL_ALCHEMY_CONN` — only needed if running Airflow
- `API_HOST`, `API_PORT` — defaults are fine for local dev
- `VITE_API_BASE_URL` — only needed once the frontend exists

## 3. Database

There's currently no schema file to run — `db/schema.sql` and all migrations in `db/migrations/` are empty. Until those are written:
- Stand up a local Postgres instance (Docker, Homebrew, or your OS package manager)
- Manually create a `prices` table matching whichever shape you settle on — see [Data Model](Data-Model) for the discrepancy to resolve first
- Load `db/seed/stores.sql`, `db/seed/products.sql`, `db/seed/sample_prices.sql` by hand if you want working sample data for `/trends`

## 4. Run the tests

This works today without any DB setup, since the 37 existing tests are ETL-only and use mocks/fixtures rather than a live database:

```bash
python -m pytest -q
```

## 5. Run the API

Once `DATABASE_URL` points at a real database with seed data loaded:

```bash
uvicorn api.main:app --reload
```

Visit `http://localhost:8000/docs` for interactive API docs, or `http://localhost:8000/health` to confirm it's up.

## 6. Frontend

Not runnable yet — `frontend/package.json` is empty, so there are no dependencies defined and nothing to `npm install`. See [Roadmap](Roadmap).

## What "run one command" will look like eventually

Once `docker-compose.yml` is written, the goal is a single `docker-compose up` that starts Postgres, runs migrations, seeds sample data, and starts the API — but that file needs the [Data Model](Data-Model) question resolved first, since the migration it runs depends on which schema shape gets picked.