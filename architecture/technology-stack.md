# 7. Technology Stack Specifications

## 7.1 Tech Stack Decision Matrix

| Layer | Selected Technology | Version | Primary Architectural Rationale |
| :--- | :--- | :--- | :--- |
| **Frontend UI** | React | 19.x | Component-based, highly reactive ecosystem with fast reconciliation for complex dashboards. |
| **Frontend Language** | TypeScript | 5.x | Enforces strict end-to-end typing, reducing runtime UI errors across data components. |
| **Build Tool** | Vite | 6.x | Lightning-fast HMR and optimized production bundling for single-page applications. |
| **Styling System** | Tailwind CSS | 3.4 / 4.x | Utility-first, zero-runtime CSS engine for consistent, modern design tokens. |
| **UI Components** | shadcn/ui | Latest | Accessible, unstyled Radix primitives with fully customizable Tailwind code. |
| **Charts** | Apache ECharts | 5.5 | Canvas/SVG rendering engine supporting 100k+ data points without layout thrashing. |
| **Maps & GIS** | MapLibre GL | 4.x | Open-source, GPU-accelerated vector map rendering with zero vendor lock-in. |
| **Backend Framework**| FastAPI (Python) | 0.111+ / Python 3.12 | High-performance async ASGI web framework with native OpenAPI schema generation. |
| **Data Validation** | Pydantic | v2.7+ | Rust-backed schema validation providing ultra-fast serialization and typing. |
| **Backend ORM** | SQLAlchemy (Async) | 2.0+ | Modern async ORM supporting complex spatial queries and explicit SQL control. |
| **Database Migrations**| Alembic | 1.13+ | Version-controlled, deterministic database schema migration engine. |
| **Database Engine** | PostgreSQL + PostGIS | PG 16 / PostGIS 3.4 | Gold-standard relational database with enterprise spatial geometry & RLS support. |
| **Caching & Queue** | Redis | 7.x | High-throughput in-memory data store for caching, session checks, and Celery broker. |
| **Background Processing**| Celery | 5.4+ | Industrial-strength distributed task queue for heavy ingestion & PDF jobs. |
| **Reverse Proxy** | Nginx | 1.26+ | High-concurrency event-driven web server for WAF rules, SSL, and static assets. |
| **Containers** | Docker & Compose | 26.x | Immutable, reproducible multi-container developer and deployment environment. |
| **Monitoring** | Prometheus & Grafana | Latest | Open-standard metric scraping, alerting, and real-time operational visualization. |

---

## 7.2 Integration Boundary for Keycloak / Enterprise IDP

The platform architecture is explicitly designed to support seamless integration with **Keycloak** or any standard **OIDC / SAML 2.0 Enterprise Identity Provider**.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      KEYCLOAK / IDP INTEGRATION BOUNDARY                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  [ Client App ] ───(1) Auth Redirect ───► [ Keycloak IDP ]             │
│        │                                        │                       │
│        ◄───(2) JWT Access Token (RS256) ────────┘                       │
│        │                                                                │
│        └───(3) HTTP Bearer Token Request ───► [ FastAPI Gateway ]       │
│                                                     │                   │
│                                                     ▼                   │
│                                            [ PyJWT Local JWKS Check ]   │
│                                                     │                   │
│                                                     ▼                   │
│                                            [ Extract User GeoScope ]    │
└─────────────────────────────────────────────────────────────────────────┘
```

1. **Decoupled Auth Handshake**: The React frontend authenticates against Keycloak using standard Authorization Code Flow with PKCE.
2. **Stateless JWT Claims**: The backend FastAPI engine validates the Keycloak-issued JWT token using Keycloak's public JWKS endpoint (`/auth/realms/{realm}/protocol/openid-connect/certs`).
3. **Claim Mapping**: Keycloak roles and custom user attributes (`state_id`, `constituency_id`) are mapped directly to Pydantic user context objects without database lookups on every request.

---

## 7.3 Technologies Intentionally Excluded & Justification

To adhere to General Engineering Rule #19 (*"Do not introduce unnecessary technologies"*) and avoid premature complexity, the following stack elements were **explicitly rejected**:

### 1. MongoDB / NoSQL Databases
- **Why Excluded**: The domain dataset is highly relational and hierarchical (`State` → `District` → `Constituency` → `Mandal` → `Village` → `Booth`). Relational integrity, ACID compliance, and SQL joins are mandatory. PostgreSQL handles JSON payload fields natively via JSONB.

### 2. Elasticsearch / OpenSearch
- **Why Excluded**: PostgreSQL's native `tsvector` / GIN indexes provide full-text searching across booth names and officer records without introducing a second database cluster to synchronize.

### 3. Apache Kafka
- **Why Excluded**: Redis + Celery provides lightweight, reliable task queuing and pub/sub. Kafka introduces extreme operational overhead (Zookeeper/KRaft, partition management) unnecessary for current ingestion rates.

### 4. Kubernetes / Microservices
- **Why Excluded**: A modular monolith deployed via Docker Compose / Docker Swarm provides clean separation of concerns without service-mesh network overhead, complex distributed tracing, and high infra costs.

### 5. TailwindCSS Version Confirmation & Standard
- **Confirmed Standard**: Tailwind CSS v3.4 with standard utility classes, custom color variables in `index.css`, and shadcn/ui design tokens.
