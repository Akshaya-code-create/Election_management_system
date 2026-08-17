# Frontend Authentication & Security Context Integration

## Security Architecture

$$\text{OIDC/JWT Token} \longrightarrow \text{AuthContext} \longrightarrow \text{SecurityContext (User, Roles, Scope)} \longrightarrow \text{Role-Aware UX} \longrightarrow \text{FastAPI + RLS Backend Enforcement}$$

---

## 1. Bearer Token Propagation

The central API client automatically injects:
```http
Authorization: Bearer <jwt_token>
X-Request-ID: req-<timestamp>-<rand>
```

---

## 2. Dev Persona Quick-Login Protection

The development persona selector (`Super Admin`, `State Admin`, `Constituency Admin`, `Data Operator`, `Viewer`) is strictly protected by:
```typescript
{import.meta.env.DEV && (
  <DevPersonaSelector />
)}
```
Production builds exclude this block completely, ensuring credentials and roles originate exclusively from authoritative OIDC identity providers.

---

## 3. Session Expiration & 401 Handling

When an API request returns `401 Unauthorized`:
1. `localStorage.removeItem('auth_token')` clears expired credentials.
2. `window.dispatchEvent(new Event('auth_unauthorized'))` triggers `AuthContext` reset.
3. User is automatically redirected to `/login`.
