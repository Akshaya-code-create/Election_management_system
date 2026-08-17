# Authentication Architecture

## Overview

The platform uses enterprise **OIDC / OAuth2 Bearer Token Authentication** (Keycloak-compatible).

Clients obtain a signed JSON Web Token (JWT) from the Keycloak Identity Provider (IdP). For every API request, the Bearer token is passed via the standard `Authorization` header:

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## Token Verification Pipeline

```
Client Request Header (Authorization: Bearer <token>)
                    │
                    ▼
         verify_oidc_jwt_token()
                    │
   ├── Verify Cryptographic Signature (RS256/HS256)
   ├── Verify Issuer (`iss` == settings.OIDC_ISSUER_URL)
   ├── Verify Audience (`aud` == settings.OIDC_AUDIENCE)
   ├── Verify Expiration (`exp` > current_timestamp)
   └── Verify Not-Before (`nbf` <= current_timestamp)
                    │
                    ▼
        Extract User Subject (`sub`)
                    │
                    ▼
        Load User, Roles, Permissions & Scopes from DB
                    │
                    ▼
      Construct SecurityContext & Set PostgreSQL RLS
```

---

## Keycloak Integration Configuration

In production, token verification points to Keycloak's JSON Web Key Set (JWKS) endpoint (`/realms/{realm}/protocol/openid-connect/certs`).

### Configuration Parameters (`app/core/config.py`)
- `OIDC_ISSUER_URL`: Issuer URL matching Keycloak realm.
- `OIDC_AUDIENCE`: Target client audience.
- `OIDC_CLIENT_ID`: IdP client identifier.

---

## Anti-Spoofing & Fail-Closed Guarantee

- The backend strictly ignores untrusted client headers such as `X-User-ID`, `X-Role`, or `X-Admin`.
- Any request lacking a valid Bearer token or presenting an expired, forged, or ill-formed token fails closed immediately with `401 Unauthorized`.
- Credentials, passwords, access tokens, and secrets are NEVER logged in server logs or included in error payloads.
