# Known Issues

Bugs found during a full code review, not yet fixed. Documented here because both are the kind that pass tests and demos while being broken against real data.

---

## 1. `product_id` mismatch between load and query

**Severity:** High — this is why `/trends` only appears to work.

**Where:**
- `etl/load/postgres_loader.py` — the `INSERT` writes `store_name, product_name, price_zar, recorded_at, source`. No `product_id` column.
- `api/routers/trends.py` — the query filters `WHERE product_id = :product_id`.
- `db/seed/sample_prices.sql` — hand-written seed data that *does* include `product_id`, because it was written to match the query.

**What actually happens:** if the real ETL pipeline runs end-to-end and loads live data, `/trends` returns `[]` for every request — the loader never populates `product_id`, so the query never matches anything. The endpoint only looks functional in tests/demos because the seed data was custom-built to satisfy the query, not because the pipeline produces queryable output.

**Why the test suite doesn't catch it:** `tests/test_api.py` is currently empty — there are zero tests that exercise any API endpoint against real pipeline output. All 37 passing tests are ETL-only (extract/transform/load/pipeline).

**Fix options:**
- **Option A — match the loader.** Drop `product_id` from `trends.py`'s query; filter on `product_name` instead. One file changes. Loses referential integrity (no FK back to a `products` table).
- **Option B — match the query.** Add a lookup/upsert step to `postgres_loader.py` that resolves `product_name` → `product_id` (and `store_name` → `store_id`) against `products`/`stores` tables before inserting into `prices`. Matches the originally intended normalized design. More work, but more correct — and this only makes sense once `db/schema.sql` and migrations actually exist.

---

## 2. BusinessTech column mismatch breaks that data source entirely

**Severity:** High — this ingestion path is currently non-functional.

**Where:**
- `etl/extract/businesstech.py` (`BusinessTechParser.load()`) outputs columns: `store`, `product`, `recorded_month`, `price_zar`, `category`.
- `etl/transform/normalize.py` (`normalize_dataframe()`) requires columns: `store_name`, `recorded_at`.
- `etl/pipeline.py` concatenates both sources' output and feeds the combined frame straight into `normalize_dataframe()` with no renaming step in between.

**What actually happens:** any real BusinessTech CSV row hits `normalize_store_name()` on a missing/`NaN` `store_name` column and fails.

**Why the test suite doesn't catch it:** `tests/test_transform.py` (17 tests) only ever constructs OPE-shaped test data by hand. Nothing tests `BusinessTechParser`'s actual output against `normalize_dataframe`.

**Fix:** add a column-renaming step (`store`→`store_name`, `product`→`product_name`, `recorded_month`→`recorded_at`) either at the end of `BusinessTechParser.load()` or as an explicit step in `pipeline.py` before the concat.

---

## 3. `categorize.py` is dead code

**Severity:** Low.

`etl/transform/categorize.py` is empty and is not imported or called anywhere in `etl/pipeline.py`. The real pipeline is Extract → Normalize → Clean → Load — categorize was never wired in. Worth either implementing and wiring it in, or removing it from the architecture docs until it is.

---

## Not bugs, just not built yet

For completeness — these aren't broken, they're simply empty and shouldn't be mistaken for bugs:
- `/compare`, `/inflation`, `/basket` routers — stub functions
- `docker-compose.yml`, all three DB migrations, `db/schema.sql`
- `scripts/seed_db.sh`, `reset_db.sh`, `run_pipeline.sh`
- Entire `frontend/` directory