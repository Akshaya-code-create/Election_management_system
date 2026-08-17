# PostgreSQL Row-Level Security (RLS) Strategy

## Defense in Depth

Row-Level Security (RLS) is implemented at the PostgreSQL database engine layer as a defense-in-depth security control alongside FastAPI application-layer authorization.

Even if an application code defect or raw SQL execution occurs, the database engine enforces row filtering based on transaction-scoped session variables.

---

## Session Context Injection (`app/db/rls.py`)

Before query execution, `apply_postgres_rls_session_context` issues transaction-scoped `SET LOCAL` statements:

```sql
SET LOCAL app.current_user_id = '10000000-0000-0000-0000-000000000004';
SET LOCAL app.is_global_admin = 'false';
SET LOCAL app.authorized_state_ids = '1';
SET LOCAL app.authorized_district_ids = '1';
SET LOCAL app.authorized_constituency_ids = '1';
SET LOCAL app.authorized_mandal_ids = '1,2,3';
SET LOCAL app.authorized_village_ids = '1,2,3,4,5';
SET LOCAL app.authorized_booth_ids = '1,2,3,4,5,6,7,8';
```

> [!IMPORTANT]
> `SET LOCAL` parameters are derived ONLY from cryptographically verified JWT identity and server-side scope resolution. They CANNOT be injected or modified by client-controlled HTTP headers or request bodies.

---

## Database RLS Policy DDL

RLS policies are applied to sensitive operational and audit tables:

```sql
ALTER TABLE operational_records ENABLE ROW LEVEL SECURITY;

CREATE POLICY operational_records_scope_policy ON operational_records
    FOR SELECT
    USING (
        current_setting('app.is_global_admin', true) = 'true'
        OR booth_id = ANY(string_to_array(current_setting('app.authorized_booth_ids', true), ',')::integer[])
        OR constituency_id = ANY(string_to_array(current_setting('app.authorized_constituency_ids', true), ',')::integer[])
    );
```
