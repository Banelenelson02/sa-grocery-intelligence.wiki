# Architecture

Status note: `/trends` is implemented. `/compare`, `/inflation`, `/basket` are stubs — their diagrams below show the *intended* design, based on the analytics SQL already written in `db/analytics/`.

## System Architecture

Two data sources feed a pipeline that lands data in Postgres. FastAPI serves it to a React dashboard.

```mermaid
flowchart TD
    subgraph Sources["Data Sources"]
        OPE["Open Price Engine API<br/>(Pick n Pay, Woolworths) — daily"]
        BT["BusinessTech CSV<br/>(7 stores) — monthly"]
    end

    subgraph ETL["ETL Pipeline (etl/)"]
        EX["Extract<br/>open_price_engine.py / businesstech.py"]
        NORM["Normalize<br/>normalize.py"]
        CLEAN["Clean / Validate<br/>clean.py"]
        LOAD["Load<br/>postgres_loader.py (upsert)"]
    end

    subgraph Orchestration["Airflow (dags/)"]
        DAG1["daily_prices_dag.py"]
        DAG2["monthly_basket_dag.py"]
    end

    DB[("PostgreSQL — prices table")]

    subgraph API["FastAPI (api/)"]
        R1["/trends — implemented"]
        R2["/compare — stub"]
        R3["/inflation — stub"]
        R4["/basket — stub"]
    end

    FE["React Dashboard — not yet built"]

    OPE --> EX
    BT --> EX
    EX --> NORM --> CLEAN --> LOAD --> DB
    DAG1 -. triggers .-> EX
    DAG2 -. triggers .-> EX
    DB --> R1 & R2 & R3 & R4
    R1 & R2 & R3 & R4 --> FE
```

Note: `etl/transform/categorize.py` exists but is **not** wired into `pipeline.py` — the real flow is Extract → Normalize → Clean → Load, no categorize step.

## Endpoint Sequence: `GET /trends` (implemented)

```mermaid
sequenceDiagram
    participant FE as Dashboard
    participant API as FastAPI /trends
    participant DB as PostgreSQL

    FE->>API: GET /trends?product_id=5&weeks=12
    API->>API: validate product_id>0, 1<=weeks<=52
    API->>DB: SELECT ... FROM prices WHERE product_id=:id, LAG() window for week-over-week %
    DB-->>API: rows (recorded_at, store_name, price_zar, week_over_week_change)
    API->>API: map rows -> List[PricePoint]
    API-->>FE: 200 OK [PricePoint, ...]
```

See [Known Issues](Known-Issues) — this query assumes `prices.product_id` exists, but the loader never writes one.

## Endpoint Sequence: `GET /compare` (stub, target design)

```mermaid
sequenceDiagram
    participant FE as Dashboard
    participant API as FastAPI /compare
    participant DB as PostgreSQL

    FE->>API: GET /compare?category=Staples
    API->>DB: run store_rankings.sql — AVG(price_zar) GROUP BY store, category
    DB-->>API: rows (store_name, avg_price_zar, product_count)
    API->>API: assign rank 1..N
    API-->>FE: 200 OK [StoreRanking, ...]
```

## Endpoint Sequence: `GET /inflation` (stub, target design)

```mermaid
sequenceDiagram
    participant FE as Dashboard
    participant API as FastAPI /inflation
    participant DB as PostgreSQL

    FE->>API: GET /inflation?store_id=2&months=6
    API->>DB: run inflation.sql — monthly AVG(price_zar) per category, LAG() over month
    DB-->>API: rows (month, category, avg_price_zar, pct_change)
    API-->>FE: 200 OK [InflationPoint, ...]
```

## Endpoint Sequence: `POST /basket` (stub, target design)

```mermaid
sequenceDiagram
    participant FE as Dashboard
    participant API as FastAPI /basket
    participant DB as PostgreSQL

    FE->>API: POST /basket {items:[{product_id,qty}...], budget}
    API->>DB: fetch latest price_zar per product_id x store
    DB-->>API: price matrix
    API->>API: sum per store -> cheapest single store
    API->>API: run basket_cost.sql / split logic -> best 2-store combo
    API-->>FE: 200 OK {single_store, split_stores, saving_zar}
```