# Security Audit Logging Guide

## Overview

All security-sensitive operations, authentication attempts, authorization denials, and administrative actions are logged to the `audit_logs` database table.

---

## Event Taxonomy

- **`AUTH_SUCCESS`**: Successful user token authentication.
- **`AUTH_FAILURE`**: Failed token authentication (expired, bad signature, invalid issuer/aud).
- **`AUTHZ_DENIED`**: Authorization denial (missing permission or out-of-scope resource).
- **`ROLE_CHANGED`**: Role assignment added or revoked.
- **`PERMISSION_CHANGED`**: Permission modified for a role.
- **`SCOPE_CHANGED`**: Geographic scope added or updated for a user.
- **`SENSITIVE_DATA_ACCESS`**: Access to high-sensitivity operational or voter data.
- **`DATA_EXPORT`**: Report or dataset export requested.
- **`ADMIN_ACTION`**: System administrative modification executed.

---

## Audit Log Schema

```json
{
  "id": "c1a2b3c4-...",
  "timestamp": "2026-08-14T00:20:00Z",
  "user_id": "10000000-0000-0000-0000-000000000004",
  "username": "constadmin1",
  "action": "AUTHZ_DENIED",
  "resource_type": "Constituency",
  "resource_id": "2",
  "result_status": "DENIED",
  "correlation_id": "8f3b2a1c-9e4d-4a1b-8c2e-3f5a7b9d1e2f",
  "ip_address": "127.0.0.1",
  "user_agent": "Mozilla/5.0 ...",
  "metadata_context": {
    "requested_url": "/api/v1/geography/constituencies?district_id=9999"
  }
}
```

> [!IMPORTANT]
> The audit system automatically strips all sensitive fields (`password`, `token`, `access_token`, `secret`, `authorization`) before persisting metadata context.
