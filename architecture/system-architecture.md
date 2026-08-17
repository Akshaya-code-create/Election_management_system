# 1. System Architecture Overview

## 1.1 Architectural Vision & Objectives
The **Election Data Management & Intelligence Platform** is designed as an enterprise-grade, highly secure, scalable, and modular platform built to manage and analyze large-scale, multi-tier electoral datasets.

The system enforces a strict hierarchical data organization:
$$\text{State} \longrightarrow \text{District} \longrightarrow \text{Constituency} \longrightarrow \text{Mandal} \longrightarrow \text{Village} \longrightarrow \text{Booth} \longrightarrow \text{Operational / Field / Analytical Records}$$

### Core Architectural Goals
1. **Security & Zero-Trust Access Control**: Complete isolation of sensitive electoral data through a dual-layer authorization model (Role-Based Access Control + Geographic Data Scoping) backed by PostgreSQL Row-Level Security (RLS).
2. **Scalability & High Performance**: Efficiently handle tens of millions of operational records across 32+ constituencies, thousands of villages/booths, and field operations without browser memory overloads or API latency degradations.
3. **Modular Monolith Design**: Maintain clear separation of concerns (Clean Architecture) inside a single deployable containerized stack to eliminate premature microservices complexity while allowing future microservice extraction if needed.
4. **Type-Safe End-to-End Contracts**: Full alignment between TypeScript interfaces on the React frontend and Pydantic v2 schemas on the Python FastAPI backend.
5. **Real-time Analytics & GIS Intelligence**: Deliver responsive executive dashboards with drill-down capabilities, aggregated metrics, and vector map visualization via MapLibre GL and Apache ECharts.

---

## 1.2 Architectural Constraints & Principles

1. **Modular Monolith**: React + FastAPI + PostgreSQL/PostGIS + Redis + Celery. No microservices, Kafka, or Kubernetes until explicitly warranted by load thresholds.
2. **Strict Data Boundary Enforcement**: Database queries must be scoped to the authenticated user's geographic permissions at the API/database layer. The UI must never rely solely on client-side filtering.
3. **No Direct Public Database Access**: PostgreSQL is deployed in an isolated internal Docker bridge network with zero public port exposure.
4. **Synthetic Data Policy**: All development and testing environments use strictly generated synthetic/mock data.
5. **Zero Browser Overload**: Millions of records are processed on the server; browsers receive paginated, filtered, or aggregated datasets only.

---

## 1.3 High-Level System Architecture Diagram (Diagram A)

```mermaid
flowchart TD
    subgraph Clients["Client Layer (Public/Private Networks)"]
        Browser["Modern Web Browsers\n(React 19, TS, Vite, shadcn/ui)"]
        MobileClient["Field User Web/PWA\n(Mobile Responsive)"]
    end

    subgraph Edge["Edge & Security Layer"]
        Nginx["Nginx Reverse Proxy & WAF\n(Rate Limiting, SSL Termination, Headers)"]
    end

    subgraph AppServer["Application Layer (Modular Monolith)"]
        FastAPI["FastAPI Backend Gateway\n(Async Python 3.12)"]
        
        subgraph CoreServices["Core Domain Services"]
            AuthService["IAM & Auth Service\n(Keycloak/OIDC Ready)"]
            GeoScopeService["Geo-Scope Enforcement Engine"]
            HierarchyService["Spatial Hierarchy Service"]
            DataIngestionService["Ingestion & Validation Engine"]
            AnalyticsService["Analytics & Aggregation Engine"]
            AuditService["Audit Trail Recorder"]
        end

        Worker["Celery Background Worker\n(Async CSV Ingestion & GIS Jobs)"]
    end

    subgraph Storage["Data & Caching Layer (Internal Private Subnet)"]
        Redis[("Redis 7\n(Caching, Rate Limits, Job Queue)")]
        Postgres[("PostgreSQL 16 + PostGIS 3.4\n(RLS, Spatial Indexes, Audit Logs)")]
    end

    subgraph Identity["Enterprise Identity"]
        Keycloak["Keycloak / IDP\n(OIDC / OAuth2)"]
    end

    Browser -->|HTTPS / WSS| Nginx
    MobileClient -->|HTTPS| Nginx
    Nginx -->|HTTP Proxy / Async| FastAPI
    FastAPI -->|Validate Token| Keycloak
    FastAPI --> CoreServices
    CoreServices -->|Read / Write| Postgres
    CoreServices -->|Cache Lookups| Redis
    FastAPI -->|Enqueue Jobs| Redis
    Redis -->|Process Tasks| Worker
    Worker -->|Bulk Insert / Compute| Postgres
```

---

## 1.4 Layered Clean Architecture (Diagram B)

```mermaid
graph TD
    subgraph FrontendApp["Frontend Application (Client-Side Layer)"]
        UIComponents["shadcn/ui & Tailwind CSS Components"]
        ChartMap["ECharts & MapLibre GL Renderers"]
        StateStore["Zustand Auth & Geo Store"]
        QueryClient["TanStack Query (React Query)"]
    end

    subgraph GatewayLayer["API Gateway & Presentation Layer"]
        FastAPIRoutes["FastAPI API v1 Routers"]
        MiddlewareStack["RateLimiter | GeoScopeMiddleware | AuditLogger"]
    end

    subgraph ApplicationLayer["Application & Business Logic Layer"]
        UseCases["Use Case Handlers & Services"]
        DTOs["Pydantic Schemas & DTOs"]
    end

    subgraph DomainLayer["Core Domain Layer"]
        DomainModels["Spatial Hierarchy & Security Entities"]
        DomainEvents["Audit & System Events"]
    end

    subgraph InfrastructureLayer["Infrastructure & Persistence Layer"]
        SQLAlchemyORM["SQLAlchemy 2.0 Async ORM"]
        GeoAlchemy["GeoAlchemy2 PostGIS Adapters"]
        RedisClient["Redis Cache Adapter"]
        CeleryTasks["Celery Job Handlers"]
    end

    subgraph DatabaseLayer["Data Persistence"]
        DB[("PostgreSQL 16 + PostGIS")]
    end

    UIComponents --> StateStore
    UIComponents --> QueryClient
    QueryClient -->|JSON API| FastAPIRoutes
    FastAPIRoutes --> MiddlewareStack
    MiddlewareStack --> UseCases
    UseCases --> DTOs
    UseCases --> DomainModels
    UseCases --> SQLAlchemyORM
    SQLAlchemyORM --> GeoAlchemy
    SQLAlchemyORM --> DB
    UseCases --> RedisClient
    UseCases --> CeleryTasks
```

---

## 1.5 Dataset Hierarchy & Volumetric Scale Estimates

| Hierarchy Level | Estimated Count | Primary Spatial Identifier | Primary Attributes |
| :--- | :--- | :--- | :--- |
| **State** | 1 | `state_id` | Name, Code, Boundaries (MultiPolygon) |
| **District** | 4 - 8 | `district_id` | Name, HQ, State Reference |
| **Constituency** | 32 | `constituency_id` | Name, Number, Type (ST/SC/GEN), Boundary |
| **Mandal** | ~128 - 256 | `mandal_id` | Name, Code, Constituency Reference |
| **Village** | ~1,024 (~32 per AC) | `village_id` | Name, Census Code, Mandal Reference |
| **Booth** | ~3,000 - 5,000 | `booth_id` | Booth Number, Building Name, GPS Location (Point) |
| **Operational Records** | 5,000,000+ | `record_id` | Timestamp, Booth ID, Data Payload, User ID, Audit Hash |

This architecture ensures that all operational and field records maintain indexed foreign keys pointing to `booth_id`, `village_id`, `mandal_id`, `constituency_id`, `district_id`, and `state_id`, allowing instantaneous geographic data scoping and aggregation queries.
