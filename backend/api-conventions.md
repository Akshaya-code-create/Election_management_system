# API Conventions & Guidelines

## Base URL & Versioning

All application APIs are versioned and mounted under `/api/v1/`.

```
http://localhost:8000/api/v1/
```

---

## Standard Pagination Schema

All list endpoints accept query parameters for pagination and return a standard `PaginatedResponse[T]` envelope.

### Request Query Parameters

| Parameter | Type | Default | Constraint | Description |
| :--- | :--- | :--- | :--- | :--- |
| `page` | Integer | `1` | `>= 1` | Page number starting at 1 |
| `page_size` | Integer | `20` | `1 <= page_size <= 100` | Items per page (capped at max 100) |

### Response Envelope

```json
{
  "items": [
    {
      "id": "c1a2b3c4-...",
      "election_code": "AP-AC-2024",
      "name": "Andhra Pradesh Legislative Assembly Election 2024"
    }
  ],
  "page": 1,
  "page_size": 20,
  "total": 1
}
```

---

## Implemented Endpoints Summary

### Health Endpoints
- `GET /api/v1/health`: Overall application health.
- `GET /api/v1/health/database`: PostgreSQL connection status and latency.
- `GET /api/v1/health/redis`: Redis connection status (returns `degraded` if offline).

### Election Endpoints
- `GET /api/v1/elections`: List elections with optional `status`, `election_type_id`, and `election_year` filters.
- `GET /api/v1/elections/{election_id}`: Get detailed election by UUID.

### Geography Hierarchy Endpoints
- `GET /api/v1/geography/states`: List states.
- `GET /api/v1/geography/districts`: List districts (optional `state_id` filter).
- `GET /api/v1/geography/constituencies`: List constituencies (optional `district_id` filter).
- `GET /api/v1/geography/mandals`: List mandals (optional `constituency_id` filter).
- `GET /api/v1/geography/villages`: List villages (optional `mandal_id` filter).
- `GET /api/v1/geography/booths`: List booths (optional `village_id` filter).

---

## Filtering & Deterministic Ordering

- All list responses strictly enforce deterministic ordering (`created_at DESC, id ASC` or `id ASC`) to eliminate pagination drift.
- All UUID query parameters are strictly validated; invalid UUID formats return `422 Unprocessable Entity`.
