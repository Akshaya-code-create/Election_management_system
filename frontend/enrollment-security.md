# Phase 7 — Enrollment Security & Geographic Scope Authorization Guide

## 1. Multi-Layer Security Boundary

Security in the Election Data Platform is enforced at multiple independent layers:

```
[ React UI Navigation ]
         ↓ (RBAC permission checks: enrollment.create, enrollment.update)
[ FastAPI Router Guard ]
         ↓ (JWT validation & require_permission dependency)
[ Enrollment Service & Scope Resolver ]
         ↓ (Geographic scope validation: state, district, constituency)
[ PostgreSQL Row Level Security (RLS) ]
         ↓ (app.current_user_id & app.authorized_scope_context)
[ Database Storage ]
```

---

## 2. Server-Side Security Authority
- **Frontend Visibility vs. Server Security**: Hiding UI elements or buttons is for user experience only. All access control decisions are strictly validated server-side.
- **Header/Parameter Context Protection**: PostgreSQL RLS session variables (`app.current_user_id`, `app.authorized_scope_context`) are set strictly from cryptographically verified JWT tokens and server-side DB lookups, NEVER from client headers or query parameters.

---

## 3. IDOR & Out-of-Scope Protection
- **Direct Record Access**: Attempting to view (`GET /api/v1/enrollments/{id}`) or update (`PATCH /api/v1/enrollments/{id}`) a record outside a user's assigned geographic scope yields an immediate `403 Forbidden` response.
- **RLS Fail-Closed Policy**: If session RLS context is missing or invalid, PostgreSQL returns zero rows (`fail closed`).

---

## 4. Audit Logging
- **Event Capture**: Creating (`ENROLLMENT_CREATED`) or updating (`ENROLLMENT_UPDATED`) voter records triggers structured audit log persistence in PostgreSQL.
- **Audit Fields**: Includes `user_id`, `action`, `resource_type`, `resource_id`, `ip_address`, `user_agent`, `correlation_id`, `created_at`, and sanitizes sensitive credentials/tokens.
