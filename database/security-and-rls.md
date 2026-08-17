# 4. Security & Row-Level Security (RLS) Strategy

## 4.1 Overview

Security at the database layer is implemented via:
1. **Private Subnet Placement**: PostgreSQL is deployed inside isolated container networks with zero external public IP bindings.
2. **PostgreSQL Row-Level Security (RLS)**: Database-enforced isolation ensuring application queries cannot return rows outside the user's authorized geographic scope.
3. **Append-Only Audit Trails**: Non-repudiable logging for security compliance.

---

## 4.2 Planned PostgreSQL Row-Level Security (RLS) Policies

### 1. Enabling RLS on Target Operational Tables
```sql
ALTER TABLE operational_records ENABLE ROW LEVEL SECURITY;
ALTER TABLE import_jobs ENABLE ROW LEVEL SECURITY;
ALTER TABLE data_quality_issues ENABLE ROW LEVEL SECURITY;
```

### 2. Session Context Injection
When FastAPI receives an authenticated request, it extracts the user's scope and sets a transaction-scoped database variable before executing queries:

```sql
-- Executed inside db transaction session
SET LOCAL app.current_constituency_id = '12';
SET LOCAL app.current_user_role = 'CONSTITUENCY_ADMIN';
```

### 3. PostgreSQL RLS Isolation Policy Definition
```sql
CREATE POLICY constituency_isolation_policy ON operational_records
FOR ALL
TO app_user
USING (
    -- Super Admin or State Admin override
    current_setting('app.current_user_role', true) IN ('SUPER_ADMIN', 'STATE_ADMIN', 'SECURITY_ADMIN')
    OR
    -- Constituency scope check
    constituency_id = current_setting('app.current_constituency_id', true)::integer
);
```

---

## 4.3 Audit Log Security Architecture

### Append-Only Design
- The `audit_logs` table accepts `INSERT` queries only. `UPDATE` and `DELETE` privileges are explicitly revoked for the standard `app_user` application role.
- **Excluded Sensitive Data**: Passwords, plain text hashes, JWT access tokens, refresh tokens, TOTP secrets, and voter PII are strictly prohibited from being written to `audit_logs.metadata_context`.
