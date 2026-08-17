# 9. Dashboard & Analytics Architecture

## 9.1 Overview & Executive Vision

The **Dashboard & Analytics Architecture** provides real-time, multi-tier operational intelligence across all levels of the administrative electoral hierarchy.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    HIERARCHICAL DASHBOARD DRILL-DOWN                    │
├─────────────────────────────────────────────────────────────────────────┤
│ [ Executive Overall Summary ]                                           │
│       │                                                                 │
│       ▼                                                                 │
│ [ State Level Analytics ] (State KPIs, District Comparison Matrix)       │
│       │                                                                 │
│       ▼                                                                 │
│ [ District Level Analytics ] (District KPIs, AC Turnout Charts)         │
│       │                                                                 │
│       ▼                                                                 │
│ [ Constituency Level Analytics ] (AC KPIs, Mandal Heatmap, GIS Map)     │
│       │                                                                 │
│       ▼                                                                 │
│ [ Mandal / Village Level Analytics ] (Village Coverage, Data Quality)   │
│       │                                                                 │
│       ▼                                                                 │
│ [ Booth Level Granular Inspector ] (Booth Status, Operational Log)      │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9.2 Dashboard Drill-Down & Aggregation Architecture (Diagram J)

```mermaid
flowchart TD
    subgraph UIClient["React Dashboard Client (Browser)"]
        FilterBar["Dynamic Geographic Filter Bar\n(State -> District -> AC -> Mandal)"]
        KPIRenderer["KPI Summary Cards\n(Turnout, Coverage, Quality Index)"]
        EChartsComp["Apache ECharts Engine\n(Bar, Line, Pie, Gauge Charts)"]
        MapLibreComp["MapLibre GL Vector Map\n(Choropleth Heatmap & Booth Points)"]
    end

    subgraph DataFetchLayer["Client State & Cache Layer"]
        QueryClient["TanStack Query (React Query)\n(StaleTime: 60s, Retries: 2)"]
    end

    subgraph APIGateway["FastAPI Analytics Gateway"]
        Endpoint["GET /api/v1/analytics/summary"]
        ScopeInjector["GeoScope Injector Middleware"]
    end

    subgraph CacheDBLayer["Aggregated Storage & Caching Layer"]
        RedisCache["Redis KPI Cache\n(Key: kpi:{scope_type}:{scope_id})"]
        MatView[("Materialized Views\n(mv_constituency_summary)")]
        PostgresDB[("PostgreSQL DB\n(Indexed GROUP BY Aggregations)")]
    end

    FilterBar -->|Trigger Query| QueryClient
    QueryClient -->|GET with Geo Parameters| Endpoint
    Endpoint --> ScopeInjector
    ScopeInjector --> RedisCache
    
    RedisCache -- Cache Hit (Instant) --> Endpoint
    RedisCache -- Cache Miss --> MatView
    MatView --> PostgresDB
    PostgresDB -- Aggregated Row Payload --> RedisCache
    Endpoint -- Lightweight Aggregated JSON (<50KB) --> QueryClient
    
    QueryClient --> KPIRenderer
    QueryClient --> EChartsComp
    QueryClient --> MapLibreComp
```

---

## 9.3 Dashboard UI Component Suite

### 1. KPI Metric Summary Cards
- **Turnout Percentage Card**: Shows current aggregated voter turnout with variance indicators relative to previous timestamps.
- **Coverage Index Card**: Displays percentage of booths with verified operational records.
- **Data Quality Score Card**: Real-time indicator showing data validation pass rate (%) and unresolved anomaly counts.
- **Alert Summary Badges**: Live counters for critical field incidents or SLA breaches.

### 2. Chart Visualizations (Apache ECharts)
- **Hourly Turnout Velocity (Line Chart)**: Dynamic time-series plotting voter turnout rate per hour.
- **Constituency Comparison Matrix (Bar Chart)**: Ranked turnout and coverage metrics across 32 constituencies.
- **Data Quality Anomaly Distribution (Donut Chart)**: Breakdown of validation issues (Duplicate, Foreign Key Error, Out of Range).

### 3. Interactive GIS Map Layer (MapLibre GL)
- **Choropleth Polygon Layer**: Color-coded boundary fill representing turnout intensity per constituency/mandal.
- **Booth Point Clustering Layer**: Interactive spatial points for individual booths, showing operational status on click.

---

## 9.4 No-Full-Table-Scan & Server-Side Aggregation Rules

To comply with General Engineering Rule #9 (*"Never load millions of records into the browser"*):

1. **Aggregation at SQL Layer**: All dashboard metric queries use explicit `COUNT()`, `SUM()`, `AVG()`, and `GROUP BY` SQL statements.
   ```sql
   SELECT 
       constituency_id, 
       COUNT(booth_id) AS total_booths, 
       AVG(turnout_rate) AS mean_turnout
   FROM operational_records
   WHERE state_id = 1 AND constituency_id = 12
   GROUP BY constituency_id;
   ```
2. **Strict Payload Caps**: Analytics responses return aggregated arrays of at most 100 data points (e.g. 32 constituencies), maintaining payload sizes under 50KB.
3. **Client-Side Virtualization**: Data tables displaying booth records use `tanstack/react-table` with virtual windowing to render only visible DOM nodes.
