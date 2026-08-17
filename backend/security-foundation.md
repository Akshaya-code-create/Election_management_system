# Security Foundation & Authorization Architecture

## Overview

The platform is designed with a defense-in-depth security strategy. Phase 3 establishes the foundation for future Keycloak / OIDC identity authentication, Role-Based Access Control (RBAC), and backend-enforced Geographic Data Scoping.

---

## Security Principles

### 1. No Fake Client-Header Security
The backend does NOT rely on untrusted client headers (such as `X-User-ID` or `X-User-Role`) for authentication or authorization.

Currently, Phase 3 endpoints operate under a explicit read-only `SecurityContext` dependency interface. In Phase 5, this dependency will decode and validate signed Keycloak JWT tokens server-side.

### 2. Backend-Enforced Geographic Data Scoping
Data visibility will be restricted at the database query layer based on user roles:

$$\text{User} \longrightarrow \text{Role} \longrightarrow \text{Permissions} \longrightarrow \text{Geographic Scope} \longrightarrow \text{SQL Query Predicate}$$

Frontend filtering alone is considered insufficient for security. All data queries accept a `GeographicScope` payload to inject `WHERE` predicates into SQLAlchemy query layers automatically.

### 3. Request Correlation & Tracing
Every request is stamped with a unique `X-Request-ID` correlation UUID via `CorrelationIdMiddleware`. If a client sends an `X-Request-ID` header, it is preserved and echoed back in the response headers and log entries.

### 4. HTTP Security Headers
The application enforces standard security headers:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Content-Security-Policy`: Environment-aware. Allows inline scripts/styles for Swagger UI (`/docs`) in `development` mode, while strictly locking down resource sources in `production` mode.

### 5. CORS Enforcement
Production CORS requires explicit origin listing in `CORS_ORIGINS`. Wildcard origins (`allow_origins=["*"]`) are strictly prohibited in production settings.

### 6. OpenAPI Documentation Protection
In `development`, OpenAPI docs are served at `/docs` and `/redoc`. In `production` (`APP_ENV=production`), `docs_url`, `redoc_url`, and `openapi_url` are disabled to prevent public API schema exposure.
