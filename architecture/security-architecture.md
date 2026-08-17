# 4. Security Architecture

## 4.1 Overview & Zero-Trust Principles

Security is the primary non-functional requirement of the **Election Data Management & Intelligence Platform**. The security architecture follows a **Zero-Trust Defense-in-Depth Model**.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ZERO-TRUST SECURITY STACK                            │
├─────────────────────────────────────────────────────────────────────────┤
│ 1. Network Boundary: Nginx Reverse Proxy / WAF / HSTS / TLS 1.3         │
│ 2. Edge Rate Limiting: IP & User Route Limits (Redis / Slowapi)         │
│ 3. Identity Verification: Keycloak OIDC JWT + MFA (TOTP)                │
│ 4. Application AuthZ: Role-Based Access Control (RBAC Matrix)            │
│ 5. Data Scope AuthZ: Geographic Boundary Middleware (State -> Booth)     │
│ 6. Database Hardening: PostgreSQL Row-Level Security (RLS)              │
│ 7. Storage Cryptography: AES-256-GCM Field Encryption & TLS In-Transit   │
│ 8. Non-Repudiation: Immutable Audit Logs + SHA-256 Digest Signatures    │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4.2 Security Architecture Diagram (Diagram D)

```mermaid
flowchart TD
    subgraph External["External Network"]
        Client["Client Browser / Mobile"]
    end

    subgraph Perimeter["Perimeter Defense"]
        WAF["Nginx Reverse Proxy & WAF\n(SSL Termination, Rate Limiting, OWASP Rules)"]
    end

    subgraph AuthLayer["Identity & Access Control"]
        IDP["Keycloak Identity Provider\n(OIDC, JWT RS256, MFA TOTP)"]
        JWTVat["FastAPI JWT Validator\n(JWKS Public Key Verification)"]
        RBACEngine["RBAC Enforcement Engine\n(Role -> Permissions)"]
        GeoEngine["Geo-Scope Enforcement Engine\n(User -> Geographic Scope)"]
    end

    subgraph DataSecurity["Data Layer Defense"]
        RLS["PostgreSQL Row-Level Security (RLS)\n(USING constituency_id = current_setting)"]
        FieldEnc["AES-256-GCM Field Encryption\n(Sensitive Operational Fields)"]
        AuditEngine["Tamper-Evident Audit Recorder\n(SHA-256 HMAC Signatures)"]
        DB[(PostgreSQL + PostGIS DB\nPrivate Subnet / No Public IP)]
    end

    Client -->|HTTPS / TLS 1.3| WAF
    WAF -->|Forward Request| JWTVat
    JWTVat -->|Fetch JWKS Keys| IDP
    JWTVat --> RBACEngine
    RBACEngine --> GeoEngine
    GeoEngine --> RLS
    RLS --> FieldEnc
    FieldEnc --> DB
    GeoEngine --> AuditEngine
    AuditEngine --> DB
```

---

## 4.3 Identity & Authentication Architecture

### 1. Keycloak & Enterprise OIDC Ready Architecture
- The backend API receives JSON Web Tokens (JWT) in the `Authorization: Bearer <TOKEN>` header.
- Token validation is executed locally using Keycloak's **JSON Web Key Set (JWKS)** public keys (`RS256` signing algorithm).
- Decentralized token verification guarantees zero-latency remote authentication calls per request while enabling single sign-on (SSO) and central credential lifecycle management.

### 2. MFA / 2FA Standard
- Multi-Factor Authentication is enforced for all administrative and operational roles (`Super Admin`, `State Admin`, `District Admin`, `Constituency Admin`, `Data Operator`).
- Standard: **TOTP (Time-Based One-Time Password)** RFC 6238 via authenticator applications (Google Authenticator, Microsoft Authenticator) or hardware tokens.

### 3. Password Storage (Fallback Local Credentials)
- If local authentication fallback is active during development, passwords are hashed using **Argon2id** (memory cost 64MB, time cost 3 iterations, parallelism 4 threads). Plaintext passwords are never logged or stored.

---

## 4.4 Dual Authorization Engine: RBAC + Geographic Data Scoping

Access control requires passing **both** layers before data is returned.

$$\text{Access Granted} \iff \text{Role Has Permission} \;\land\; \text{Data Location} \in \text{User Authorized Geo-Scope}$$

### 1. Role-Based Access Control (RBAC)
- Roles (`Super Admin`, `State Admin`, `District Admin`, `Constituency Admin`, `Data Operator`, `Field User`, `Analyst`, `Viewer`, `Security Admin`) are mapped to granular permissions (`records:read`, `records:write`, `records:export`, `users:manage`, `audit:read`).

### 2. Geographic Data Scope Authorization (`GeoScopeMiddleware`)
- Every user entity contains a `geo_scope` JSON payload:
  ```json
  {
    "scope_level": "constituency",
    "state_id": 1,
    "district_id": 4,
    "constituency_id": 12,
    "mandal_id": null,
    "booth_id": null
  }
  ```
- The `GeoScopeMiddleware` intercepts every incoming API request and injects SQL predicates directly into the query execution context:
  ```sql
  WHERE records.constituency_id = 12
  ```

### 3. PostgreSQL Row-Level Security (RLS)
- For extreme security, PostgreSQL RLS policies are applied at the database level:
  ```sql
  CREATE POLICY constituency_isolation_policy ON operational_records
  FOR ALL
  TO app_user
  USING (
    constituency_id = current_setting('app.current_user_constituency_id')::integer
    OR current_setting('app.is_super_admin') = 'true'
  );
  ```

---

## 4.5 Data Protection & Cryptography Specs

| Data State | Security Mechanism | Technical Standard |
| :--- | :--- | :--- |
| **In Transit** | TLS Encryption | TLS 1.3 / HTTPS (ECDHE-RSA-AES128-GCM-SHA256), HSTS active (max-age=31536000) |
| **At Rest (Disk)** | Storage Volume Encryption | AES-256 block encryption via AWS EBS / LUKS encrypted disk volumes |
| **At Rest (Field)**| Field-Level PII Encryption | AES-256-GCM authenticated encryption for sensitive operational fields |
| **Secrets** | Environment & Vault | Environment variables loaded via Pydantic `BaseSettings`; HashiCorp Vault ready |
| **Audit Digest** | Non-Repudiation | SHA-256 HMAC digest generated using secret key over audit record fields |

---

## 4.6 File Upload & Controlled Export Security

### Secure File Upload Rules
1. **Validation**: Check file extension AND inspect magic bytes (`FF D8 FF` for images, `50 4B 03 04` for zip/xlsx, ASCII verification for CSV).
2. **Storage Isolation**: Files are stored in a dedicated non-executable directory (`/var/uploads/staging`) with `0600` permissions.
3. **Execution Prevention**: Nginx prohibits script execution (`location /uploads { deny all; }`).

### Controlled Export Controls
1. **Export Authorization**: Only roles with `records:export` permission can trigger export jobs.
2. **Watermarking**: Exported CSV/Excel files automatically embed security classification headers (`CONFIDENTIAL - FOR INTERNAL USE ONLY - EXPORTED BY USER X AT TIMESTAMP Y`).
3. **Audit Logging**: Every export event logs user ID, timestamp, filters applied, and total row count.

---

## 4.7 Audit Trail & Compliance

All state-modifying operations generate an immutable record in `audit_logs`:

| Column Name | Type | Description |
| :--- | :--- | :--- |
| `audit_id` | `UUID` | Primary key |
| `timestamp` | `TIMESTAMPTZ` | Microsecond timestamp |
| `actor_id` | `UUID` | User ID of requester |
| `actor_role` | `VARCHAR(50)` | Role at time of action |
| `action` | `VARCHAR(50)` | `CREATE`, `UPDATE`, `DELETE`, `EXPORT`, `LOGIN_FAILED` |
| `resource_type` | `VARCHAR(50)` | `booths`, `operational_records`, `users` |
| `resource_id` | `VARCHAR(100)`| Target entity ID |
| `geo_scope` | `JSONB` | User's active geographic scope |
| `ip_address` | `INET` | IPv4/IPv6 address |
| `status` | `VARCHAR(20)` | `SUCCESS`, `FAILURE`, `DENIED` |
| `hmac_signature`| `VARCHAR(64)` | SHA-256 digest of record contents |
