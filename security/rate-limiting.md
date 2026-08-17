# Rate Limiting & Abuse Prevention Policy

## Overview

The platform implements Redis-backed rate limiting with in-memory fallback. Rate limits are applied per client IP address and endpoint classification to prevent denial-of-service (DoS) and brute-force attacks.

---

## Endpoint Rate Limit Tiers

| Endpoint Tier | Limit | Window | Purpose |
| :--- | :--- | :--- | :--- |
| **Authentication** | `20 req` | `60s` | Protects login and token verification endpoints against brute-force probing. |
| **Normal API Reads** | `120 req` | `60s` | Standard operational and geography read APIs. |
| **Administrative Operations** | `30 req` | `60s` | User management, role modification, and audit log queries. |
| **Data Exports** | `10 req` | `60s` | Prevents excessive resource consumption during report generation. |
| **Health Checks** | `60 req` | `60s` | Protects monitoring endpoints from becoming unrestricted attack surfaces. |

---

## Rate Limit Response

When a client exceeds the allocated threshold, the rate limiter dependency raises `RateLimitError` and returns `429 Too Many Requests`:

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Please try again later.",
    "request_id": "8f3b2a1c-9e4d-4a1b-8c2e-3f5a7b9d1e2f"
  }
}
```
