# Typed API Client & Error Handling Specification

## Centralized API Client (`frontend/src/api/client.ts`)

```typescript
export async function apiClient<T>(endpoint: string, options: RequestInit = {}): Promise<T>
```

---

## Error Handling Matrix

| HTTP Status | Exception Code | User-Facing Message / UI Action |
| :---: | :--- | :--- |
| **401** | `UNAUTHORIZED` | Clears token, dispatches `auth_unauthorized`, redirects to `/login`. |
| **403** | `FORBIDDEN` | Displays "403 — Access Denied. You do not have permission or authorized scope." |
| **404** | `NOT_FOUND` | Displays "Requested record was not found or is outside authorized scope." |
| **422** | `VALIDATION_ERROR` | Displays input validation error messages. |
| **429** | `RATE_LIMITED` | Displays "Too many requests. Please try again shortly." |
| **500** | `INTERNAL_ERROR` | Displays generic operational error without leaking SQL/stack trace details. |
