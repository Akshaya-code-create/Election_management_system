# Platform Threat Model & Security Controls

## Threat Matrix

| Threat Category | Potential Impact | Mitigation & Security Control |
| :--- | :--- | :--- |
| **Credential Theft** | Unauthorized access to user persona | OIDC/Keycloak integration with MFA, short-lived JWT access tokens (60 mins), no hardcoded production credentials. |
| **Token Abuse / Forgery** | Impersonation of administrative roles | Asymmetric RS256 signature verification, strict `iss` and `aud` claim checks. |
| **Insecure Direct Object Reference (IDOR)** | Accessing neighboring constituency data via URL manipulation | `validate_geographic_access` dependency and server-side scope filtering on every route. |
| **Privilege Escalation** | Regular user invoking admin APIs | Granular `require_permission` RBAC checks on route handlers. |
| **Cross-Scope Data Leakage** | User viewing records outside assigned district | 6-tier hierarchical scope inheritance and DB query predicate filtering. |
| **Cross-Election Leakage** | Accessing Election B data using Election A authorization | Composite `User + Election + Geographic Scope` validation. |
| **SQL Injection** | Unauthorized database manipulation | SQLAlchemy 2.x parameterized queries and ORM abstractions. |
| **Insider Misuse** | Administrative data tampered or leaked | Immutably logged `AuditLog` records stamped with correlation ID, user ID, IP address, and timestamp. |
| **Information Disclosure Side Channel** | Probing whether non-authorized UUIDs exist | Uniform `403 Forbidden` / `404 Not Found` response payloads without distinguishing entity existence. |
| **Credential & Token Leakage in Logs** | Secrets visible in system log aggregators | Structured `ContextualJSONFormatter` with automatic key redaction for passwords, secrets, and tokens. |
