# Testing Strategy & Verification Guide

## Overview

The platform mandates automated testing against the actual target database (**PostgreSQL 16+** via `asyncpg`) to guarantee real schema compatibility, transaction behavior, constraints, and query performance.

---

## Test Execution Instructions

### 1. Execute Automated Pytest Integration Suite

Run pytest from the project backend root:

```powershell
python -m pytest backend/tests -v
```

### 2. Execute API Performance Benchmark Script

Run the standalone API performance benchmark script against the synthetic dataset:

```powershell
python backend/scripts/test_api_performance.py
```

---

## Test Suite Coverage

### Health Endpoint Suite (`tests/integration/test_health.py`)
- Application status check (`/api/v1/health`).
- PostgreSQL database connection check (`/api/v1/health/database`).
- Redis connectivity check (`/api/v1/health/redis`).

### Election Endpoint Suite (`tests/integration/test_elections.py`)
- List elections default pagination bounds.
- Status and election year filtering.
- Enforcement of maximum page size (100).
- Get election by valid UUID.
- Get election by non-existent UUID (returns 404 with standard error envelope).
- Invalid UUID validation (returns 422).

### Geography Endpoint Suite (`tests/integration/test_geography.py`)
- States listing.
- Districts by state ID.
- Constituencies by district ID.
- Mandals by constituency ID.
- Villages by mandal ID.
- Booths by village ID.
- Non-existent parent ID (returns empty list with total=0).
- Deterministic ordering validation.

### Security & Error Handling Suite (`tests/integration/test_security.py`)
- Request correlation ID auto-generation and client propagation (`X-Request-ID`).
- Security header presence (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Content-Security-Policy`).
- Configurable CORS allowed origin verification.
- Error response sanitization (verifies no database passwords, SQL statements, or file paths are exposed).
