# Roadmap

Rough priority order — earlier items unblock later ones.

## 1. Resolve the data model question
Decide: denormalized `prices` (matches current loader) or normalized with `store_id`/`product_id` FKs (matches original ERD). See [Data Model](Data-Model). Nothing below this should get built until this is settled — migrations, the stub endpoints, and the frontend's API clients all depend on knowing the real shape of `prices`.

## 2. Fix the two known bugs
- `product_id` mismatch between `postgres_loader.py` and `trends.py`
- BusinessTech column mismatch (`store`/`recorded_month` vs `store_name`/`recorded_at`) breaking that entire ingestion path

Full detail on both in [Known Issues](Known-Issues).

## 3. Write the DB migrations
`db/schema.sql` and all three files in `db/migrations/` are empty. Once the data model decision from step 1 is made, write the actual `CREATE TABLE` statements.

## 4. Add API-layer tests
`tests/test_api.py` currently has zero tests. This is how the `product_id` bug went unnoticed — the 37 passing tests only cover ETL, not the endpoints. At minimum: a test that runs the real pipeline against a test DB and confirms `/trends` returns non-empty results for known input.

## 5. Implement the stub endpoints
`/compare`, `/inflation`, `/basket` — the underlying analytics SQL already exists in `db/analytics/`, they just need to be wired into their router files the way `/trends` is.

## 6. Write `docker-compose.yml`
One command to bring up Postgres + migrations + seed data + API. Depends on step 3 existing.

## 7. Build the frontend
Every file in `frontend/` is currently empty/scaffolded. Once the API endpoints are real (step 5), build out `App.jsx`, the components (`PriceTrendChart`, `StoreComparisonTable`, `InflationHeatmap`, `BasketOptimizer`), and their corresponding hooks/API clients.

## 8. `etl/transform/categorize.py`
Currently empty and not wired into `pipeline.py`. Decide whether categorization is a lookup table, a rules engine, or manual tagging in the BusinessTech CSV — then either implement and wire it in, or remove it from the architecture docs.