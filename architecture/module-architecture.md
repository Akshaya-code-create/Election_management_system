# 2. Module Architecture

## 2.1 Functional Module Overview

The Election Data Management & Intelligence Platform is structured into 16 discrete, highly decoupled functional modules within a clean modular monolith layout.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      MODULE DECOUPLING FRAMEWORK                        │
├──────────────────────────┬──────────────────────┬───────────────────────┤
│ Core & Foundation        │ Domain Operational   │ Intelligence & Output │
├──────────────────────────┼──────────────────────┼───────────────────────┤
│ 1. Hierarchy Management  │ 6. Operational Data  │ 7. Executive Dashboard│
│ 2. Identity & Access     │ 4. Data Ingestion    │ 8. GIS & Vector Map   │
│ 3. Geo-Scope Authorization│ 5. Validation/Quality│ 9. Reporting Engine   │
│ 11. Audit & Compliance   │ 15. Celery Async Task│ 10. Controlled Export │
│ 12. Security/Rate Limit  │ 13. Notification     │ 16. Prometheus/Grafana│
└──────────────────────────┴──────────────────────┴───────────────────────┘
```

---

## 2.2 Detailed Module Specifications

### Module 1: Spatial Hierarchy Management (`app.modules.hierarchy`)
- **Responsibilities**: Manages administrative tree nodes (`State` → `District` → `Constituency` → `Mandal` → `Village` → `Booth`).
- **Interfaces**: Exposes hierarchical tree lookups, parent-child navigation, and PostGIS spatial boundary retrievals.
- **Dependencies**: Database PostgreSQL/PostGIS.

### Module 2: Identity & Access Management - IAM (`app.modules.iam`)
- **Responsibilities**: Handles user authentication, Keycloak OIDC JWT token validation, RSA signature checks, and local fallback credentials.
- **Interfaces**: `validate_token()`, `get_current_user()`, `check_role_permissions()`.
- **Dependencies**: Redis (for token blocklists/session caches), Keycloak IDP.

### Module 3: Geographic Authorization Engine (`app.modules.geoscope`)
- **Responsibilities**: Implements `GeoScopeMiddleware` and dependency injectors to append scope predicates (`state_id = X AND constituency_id = Y`) to every API request and ORM query.
- **Interfaces**: `apply_geo_scope(query, user_scope)`.
- **Dependencies**: IAM Module, Hierarchy Module.

### Module 4: Data Ingestion & Staging Engine (`app.modules.ingestion`)
- **Responsibilities**: Handles high-volume CSV/Excel file uploads, streams raw data into isolated `staging_records` tables, and computes file checksums (SHA-256).
- **Interfaces**: `upload_file()`, `stage_batch()`, `trigger_transformation()`.
- **Dependencies**: Background Worker (Celery), Audit Module.

### Module 5: Data Validation & Quality Engine (`app.modules.validation`)
- **Responsibilities**: Executes rule-based validation (schema validation, foreign key checks, duplicate detection algorithms, range checks) on staged data before production promotion.
- **Interfaces**: `validate_staged_dataset()`, `generate_quality_report()`.
- **Dependencies**: Hierarchy Module, Data Ingestion Module.

### Module 6: Operational Record Management (`app.modules.records`)
- **Responsibilities**: Core CRUD operations for operational, field, and analytical records tied to specific booths.
- **Interfaces**: `get_records_paginated()`, `create_record()`, `update_record()`.
- **Dependencies**: GeoScope Engine, Audit Module, PostgreSQL.

### Module 7: Executive Dashboard & Analytics (`app.modules.analytics`)
- **Responsibilities**: Aggregates metrics (KPIs, turnout rates, booth coverage, operational status) across hierarchy levels using optimized database GROUP BY queries and cached materialized views.
- **Interfaces**: `get_hierarchy_kpis()`, `get_trend_series()`.
- **Dependencies**: Operational Records, Redis Cache, Hierarchy Module.

### Module 8: GIS & Mapping Service (`app.modules.gis`)
- **Responsibilities**: Generates MapLibre-compatible GeoJSON boundaries, vector tile layers, and spatial point clustering for booths and operational heatmaps.
- **Interfaces**: `get_constituency_geojson()`, `get_booth_spatial_points()`.
- **Dependencies**: PostGIS, Hierarchy Module, Redis Cache.

### Module 9: Reporting Engine (`app.modules.reporting`)
- **Responsibilities**: Generates automated summaries, PDF status sheets, and statistical aggregations for executive decision-making.
- **Interfaces**: `generate_summary_report()`, `schedule_report_task()`.
- **Dependencies**: Analytics Module, Celery Worker.

### Module 10: Controlled Data Export Service (`app.modules.export`)
- **Responsibilities**: Manages secure, audited data exports (CSV/Excel) with row limits, mandatory security classification watermarks, and cryptographic hash verification.
- **Interfaces**: `request_export()`, `download_export_file()`.
- **Dependencies**: GeoScope Engine, Audit Module, Celery.

### Module 11: Audit Logging & Compliance Engine (`app.modules.audit`)
- **Responsibilities**: Implements non-repudiable audit recording for all state-changing API operations (Create, Update, Delete, Export, Login).
- **Interfaces**: `log_event(actor_id, action, resource, scope, ip)`.
- **Dependencies**: PostgreSQL `audit_logs` table.

### Module 12: Security & Rate Limiting Engine (`app.modules.security`)
- **Responsibilities**: Enforces IP/User rate limits (`slowapi`), CORS policies, HTTP security headers, and request payload size validation.
- **Interfaces**: `rate_limit_middleware`, `sanitize_input()`.
- **Dependencies**: Redis.

### Module 13: Notification Engine (`app.modules.notifications`)
- **Responsibilities**: Dispatches system alerts, data ingestion failure notices, and security alert events to authorized administrators.
- **Interfaces**: `send_system_alert()`, `notify_user()`.
- **Dependencies**: Celery Worker, Redis.

### Module 14: System Administration & Config (`app.modules.admin`)
- **Responsibilities**: Manages system feature flags, role assignment, user onboarding, and global application parameters.
- **Interfaces**: `manage_users()`, `update_system_config()`.
- **Dependencies**: IAM Module, Audit Module.

### Module 15: Background Task Worker Engine (`app.modules.tasks`)
- **Responsibilities**: Executes heavy computational workloads (bulk CSV processing, spatial calculations, cache pre-warming) asynchronously via Celery.
- **Interfaces**: `celery_app`, task decorators.
- **Dependencies**: Redis Broker, PostgreSQL.

### Module 16: Monitoring & Health Infrastructure (`app.modules.monitoring`)
- **Responsibilities**: Exposes Prometheus metrics (`/metrics`), DB health probes (`/health/live`, `/health/ready`), and task queue status.
- **Interfaces**: `prometheus_metrics_endpoint()`.
- **Dependencies**: FastAPI, PostgreSQL, Redis.

---

## 2.3 Module Dependency Diagram (Diagram F)

```mermaid
graph TD
    subgraph CoreFoundation["Core Infrastructure & Security"]
        IAM["IAM Module (2)"]
        GeoScope["Geo-Scope Engine (3)"]
        Audit["Audit Engine (11)"]
        SecLim["Security & Rate Limit (12)"]
    end

    subgraph DataDomain["Domain & Data Ingestion"]
        Hierarchy["Hierarchy Module (1)"]
        Ingestion["Ingestion Module (4)"]
        Validation["Validation Module (5)"]
        Records["Operational Records (6)"]
    end

    subgraph AnalyticsGIS["Analytics & Presentation"]
        Analytics["Executive Analytics (7)"]
        GIS["GIS & Map Service (8)"]
        Reporting["Reporting Engine (9)"]
        Export["Controlled Export (10)"]
    end

    subgraph AsyncInfra["Async & Operations"]
        CeleryWorker["Background Tasks (15)"]
        Notification["Notification Engine (13)"]
        Admin["Admin Module (14)"]
        Monitoring["Monitoring Infra (16)"]
    end

    IAM --> GeoScope
    GeoScope --> Records
    Hierarchy --> Records
    Ingestion --> Validation
    Validation --> Records
    Records --> Analytics
    Records --> GIS
    Analytics --> Reporting
    Records --> Export
    
    Ingestion --> CeleryWorker
    Export --> CeleryWorker
    Reporting --> CeleryWorker
    
    Records --> Audit
    Export --> Audit
    Admin --> Audit
    
    SecLim --> IAM
    Monitoring --> CoreFoundation
```
