# Backend Architecture Guide

## Overview

The Election Data Management & Intelligence Platform backend is built on **Python 3.12+**, **FastAPI**, **Pydantic v2**, **SQLAlchemy 2.x**, and **PostgreSQL 16+**.

The backend architecture strictly follows the **Router → Service → Repository → ORM → Database** layered pattern to ensure clean separation of concerns, testability, and future scalability.

```
                  ┌─────────────────────────────────┐
                  │       FastAPI API Router        │
                  │  (app/api/v1/*.py, OpenAPI UI)  │
                  └────────────────┬────────────────┘
                                   │
                                   ▼
                  ┌─────────────────────────────────┐
                  │          Service Layer          │
                  │      (app/services/*.py)        │
                  └────────────────┬────────────────┘
                                   │
                                   ▼
                  ┌─────────────────────────────────┐
                  │        Repository Layer         │
                  │    (app/repositories/*.py)      │
                  └────────────────┬────────────────┘
                                   │
                                   ▼
                  ┌─────────────────────────────────┐
                  │    SQLAlchemy 2.x AsyncSession  │
                  │    (postgresql+asyncpg engine)  │
                  └────────────────┬────────────────┘
                                   │
                                   ▼
                  ┌─────────────────────────────────┐
                  │    PostgreSQL 16 Database       │
                  └─────────────────────────────────┘
```

---

## Directory Structure

```
backend/
├── app/
│   ├── api/
│   │   └── v1/
│   │       ├── router.py       # Central v1 Router
│   │       ├── health.py       # Health Check APIs
│   │       ├── elections.py    # Elections Read APIs
│   │       └── geography.py    # Geography Read APIs
│   │
│   ├── core/
│   │   ├── config.py          # Typed Pydantic Settings
│   │   ├── database.py        # AsyncEngine & Session Factory
│   │   ├── redis.py           # Async Redis Client Abstraction
│   │   ├── logging.py         # Structured JSON Logging
│   │   ├── middleware.py      # Request Correlation & Security Headers
│   │   ├── ratelimit.py       # Rate Limiter Foundation
│   │   ├── security.py        # Security & Scope Abstraction
│   │   └── exceptions.py      # Custom Exceptions & Handlers
│   │
│   ├── models/                # SQLAlchemy ORM Models
│   │   ├── election.py
│   │   ├── geography.py
│   │   └── operational.py
│   │
│   ├── schemas/               # Pydantic v2 DTO Schemas
│   │   ├── common.py
│   │   ├── health.py
│   │   ├── election.py
│   │   ├── geography.py
│   │   └── error.py
│   │
│   ├── repositories/          # Data Access Repositories
│   │   ├── election_repository.py
│   │   └── geography_repository.py
│   │
│   ├── services/              # Business Logic Layer
│   │   ├── election_service.py
│   │   └── geography_service.py
│   │
│   └── main.py                # FastAPI Application & Lifespan Hooks
│
├── tests/
│   ├── conftest.py            # Async Test Fixtures
│   └── integration/           # Integration Test Suite
│       ├── test_health.py
│       ├── test_elections.py
│       ├── test_geography.py
│       └── test_security.py
│
├── scripts/                   # Utility & Benchmark Scripts
│   ├── seed_data.py
│   └── test_api_performance.py
│
├── requirements.txt
└── .env.example
```

---

## Component Responsibilities

### 1. API Routers (`app/api/v1/`)
- Define HTTP routes, methods, and URL parameters under `/api/v1`.
- Accept and validate HTTP requests using Pydantic DTO schemas.
- Enforce rate-limiting and security dependencies.
- Pass validated parameters to the Service layer.

### 2. Service Layer (`app/services/`)
- Contains all domain logic and orchestration.
- Converts ORM entities returned by repositories into clean Pydantic response models.
- Does NOT perform raw database queries or handle HTTP requests directly.

### 3. Repository Layer (`app/repositories/`)
- Encapsulates all SQLAlchemy 2.x async queries (`select`, `where`, `order_by`, `limit`, `offset`).
- Enforces server-side pagination and deterministic sorting.
- Returns raw SQLAlchemy ORM entities or scalar totals.

### 4. Core Infrastructure (`app/core/`)
- `config.py`: Single source of truth for configuration parameters.
- `database.py`: Manages the `AsyncEngine` connection pool and `get_db_session` dependency.
- `redis.py`: Optional Redis connection manager with degraded fallback mode.
- `middleware.py`: Injects request correlation IDs (`X-Request-ID`) and security headers.
- `exceptions.py`: Centralized exception translation to standardized JSON error responses.

---

## PostGIS Dependency Status

> [!NOTE]
> The current PostgreSQL environment does NOT have the PostGIS binary extension enabled.
> Non-GIS API endpoints (Elections, States, Districts, Constituencies, Mandals, Villages, Booths) are fully functional against standard PostgreSQL DDL.
> PostGIS will be formally integrated as a required dependency during the dedicated GIS module phase.
