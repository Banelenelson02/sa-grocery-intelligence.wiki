<html><head></head><body><h1>Data Model</h1>
<p>Two versions of this page exist in tension: the <strong>normalized design</strong> the README/ERD originally described, and the <strong>real shape</strong> the code actually reads and writes. This page documents both, because the gap between them is the root cause of the <a>Known Issues</a>.</p>
<h2>Intended (normalized) design</h2>
<pre><code class="language-mermaid">erDiagram
    stores {
        int id PK
        varchar name
        varchar chain
        varchar region
    }
    products {
        int id PK
        varchar name
        varchar category
        varchar subcategory
        varchar unit
        varchar barcode
    }
    prices {
        int id PK
        int product_id FK
        int store_id FK
        numeric price_zar
        boolean on_promotion
        timestamptz recorded_at
        varchar source
    }
    baskets {
        int id PK
        varchar name
        timestamptz created_at
    }
    basket_items {
        int basket_id FK
        int product_id FK
        int quantity
    }
    stores ||--o{ prices : store_id
    products ||--o{ prices : product_id
    products ||--o{ basket_items : product_id
    baskets ||--o{ basket_items : basket_id
</code></pre>
<p>This is what <code>db/seed/sample_prices.sql</code>, <code>db/seed/products.sql</code>, and <code>db/seed/stores.sql</code> assume. <strong>None of this is actually defined anywhere</strong> — <code>db/schema.sql</code> and all three files in <code>db/migrations/</code> are currently empty. This ERD is aspirational, not applied SQL.</p>
<h2>What the code actually reads and writes</h2>
<p>Three files disagree on what <code>prices</code> looks like:</p>

File | Columns it uses
-- | --
etl/load/postgres_loader.py (writes) | store_name, product_name, price_zar, recorded_at, source — no product_id
api/routers/trends.py (reads) | product_id, store_name, price_zar, recorded_at — no product_name
db/seed/sample_prices.sql (test data) | product_id, store_name, price_zar, on_promotion, recorded_at, source — hand-written to match the query, not the loader


<p><strong>Practical consequence:</strong> if the real pipeline runs and loads real data, the <code>prices</code> rows it produces have no <code>product_id</code>. Query the API for trends and you get <code>[]</code> — every time, for every product — because <code>trends.py</code> filters on a column the loader never populates. It only looks correct today because the seed data was custom-built to satisfy the query. See <a>Known Issues #1</a> for the two ways to close this gap.</p>
<h2>Recommendation</h2>
<p>Before writing <code>db/migrations/0001_init_tables.sql</code>, decide which shape <code>prices</code> is actually going to be:</p>
<ul>
<li><strong>Fully denormalized</strong> (<code>store_name</code>, <code>product_name</code> as plain text, no FK) — matches the current loader, simplest to query, no referential integrity</li>
<li><strong>Fully normalized</strong> (<code>store_id</code>, <code>product_id</code> FKs, joins required everywhere) — matches the original ERD, requires the loader to resolve/upsert <code>stores</code>/<code>products</code> rows before every insert</li>
</ul>
<p>Whichever is chosen, all three files above need to agree before this is safe to build on.</p></body></html>