# 6. Scalability Strategy

## 6.1 Overview & Performance Standard

The **Scalability Strategy** ensures that the Election Data Management & Intelligence Platform scales seamlessly from 32 constituencies to nationwide scale (hundreds of constituencies and millions of operational records) without requiring structural re-architecting.

### Performance SLA Standards
- **API Response Time ($p_{95}$)**: $< 200\text{ms}$ for paginated record queries and dashboard counters.
- **GIS Map Vector Tile Rendering**: $< 300\text{ms}$ for spatial boundaries and booth point layers.
- **Bulk Data Ingestion Throughput**: $> 5,000\text{ records/sec}$ via asynchronous background chunking.
- **Client Browser Memory**: Peak RAM usage $< 150\text{MB}$ regardless of total system dataset size.

---

## 6.2 Scalability Strategy Diagram (Diagram K)

```mermaid
flowchart TD
    subgraph ClientLevel["1. Client Browser Layer"]
        Pagination["Strict Server-Side Pagination\n(Page Limit Max 100)"]
        ClientCache["TanStack Query Cache\n(Client Stale Time 60s)"]
    end

    subgraph APIRouteLevel["2. Application Gateway Layer"]
        AsyncEngine["FastAPI Async I/O (uvicorn)\n(Non-Blocking Event Loop)"]
        APICache["Redis API Endpoint Cache\n(JSON Aggregation Keys, TTL 300s)"]
    end

    subgraph DBOptimization["3. PostgreSQL + PostGIS Optimization Layer"]
        Indexing["Composite B-Tree Indexes\n(state_id, district_id, constituency_id)"]
        SpatialGIST["PostGIS GIST Spatial Indexes\n(geom columns)"]
        MatViews["Materialized Aggregation Views\n(REFRESH MATERIALIZED VIEW CONCURRENTLY)"]
        Partitioning["Table Partitioning by State / Constituency\n(Range & Hash Partitioning)"]
    end

    subgraph AsyncWorker["4. Background Processing Queue"]
        RedisQueue["Redis Task Queue"]
        CeleryWorkers["Celery Async Worker Pool\n(Bulk CSV Ingestion & Report Generation)"]
    end

    Pagination --> AsyncEngine
    ClientCache --> AsyncEngine
    AsyncEngine --> APICache
    APICache --> Indexing
    Indexing --> SpatialGIST
    SpatialGIST --> MatViews
    MatViews --> Partitioning
    AsyncEngine --> RedisQueue
    RedisQueue --> CeleryWorkers
```

---

## 6.3 Database Indexing & Partitioning Strategy

### 1. Composite Hierarchy Indexes
To prevent full table scans when executing geographic filters, composite B-tree indexes are created on all operational tables:
```sql
-- Hierarchical lookup index
CREATE INDEX idx_operational_records_geo_hierarchy 
ON operational_records (state_id, district_id, constituency_id, mandal_id, village_id, booth_id);

-- Metric lookup index with composite ordering
CREATE INDEX idx_operational_records_metric_time 
ON operational_records (constituency_id, record_type, created_at DESC);
```

### 2. Spatial GIST Indexing
For high-performance GIS boundary checks and spatial point lookups:
```sql
CREATE INDEX idx_booths_geometry_gist ON booths USING GIST (location_geom);
CREATE INDEX idx_constituencies_geometry_gist ON constituencies USING GIST (boundary_geom);
```

### 3. Declarative Table Partitioning
When operational records exceed 10 million rows, tables are partitioned by `constituency_id` or `created_at` range:
```sql
CREATE TABLE operational_records (
    record_id UUID NOT NULL,
    constituency_id INT NOT NULL,
    booth_id INT NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL
) PARTITION BY LIST (constituency_id);
```

---

## 6.4 Aggregation & Materialized Views

Raw record calculations are executed once during batch updates and stored in Materialized Views, refreshed asynchronously via Celery:

```sql
CREATE MATERIALIZED VIEW mv_constituency_summary AS
SELECT 
    constituency_id,
    COUNT(DISTINCT booth_id) AS total_booths,
    SUM(total_voters) AS aggregate_voters,
    AVG(turnout_percentage) AS avg_turnout,
    MAX(updated_at) AS last_updated
FROM operational_records
GROUP BY constituency_id;

CREATE UNIQUE INDEX idx_mv_constituency_summary_id ON mv_constituency_summary (constituency_id);
```

Refreshing is triggered asynchronously without locking read queries:
```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_constituency_summary;
```

---

## 6.5 Redis Caching Strategy

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      REDIS CACHING KEY SCHEME                           │
├────────────────────────────────┬─────────┬──────────────────────────────┤
│ Key Pattern                    │ TTL     │ Invalidation Event           │
├────────────────────────────────┼─────────┼──────────────────────────────┤
│ `hierarchy:tree:state:{id}`    │ 86,400s │ Admin Hierarchy Update       │
│ `kpi:constituency:{ac_id}`     │ 300s    │ Ingestion Job Completion     │
│ `geojson:ac:{ac_id}`           │ 86,400s │ Spatial Boundary Edit        │
│ `user:permissions:{user_id}`   │ 1,800s  │ User Role Assignment Edit    │
└────────────────────────────────┴─────────┴──────────────────────────────┘
```

---

## 6.6 Client-Side Efficiency Rules

1. **Strict Cursor & Offset Pagination**: All list endpoints mandate `page` and `limit` (default: 20, max: 100). Requests demanding $>100$ records are rejected with `400 Bad Request`.
2. **Field Selection / Projection**: APIs accept `fields=id,name,turnout` to return lean JSON payloads.
3. **Optimized Map Tiling**: Vector map tiles are rendered using protocol buffers (MVT) or lightweight GeoJSON, preventing large spatial payload transfers.
