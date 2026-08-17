# Phase 7 — Enrollment Validation & Error Handling Guide

## 1. Client-Side Field Validation Rules

All client-side form validations are executed before dispatching network requests:

| Field | Rule | Error Message |
|---|---|---|
| **District** | Mandatory | `District selection is required.` |
| **Constituency** | Mandatory | `Assembly Constituency is required.` |
| **Mandal** | Mandatory | `Mandal selection is required.` |
| **Village/Town** | Mandatory | `Village / Town selection is required.` |
| **Full Name** | Non-empty trimmed string | `Full name is required.` |
| **Father/Husband Name** | Non-empty trimmed string | `Father's or husband's name is required.` |
| **Date of Birth** | Non-empty, `< today` | `Date of birth cannot be today or in the future.` |
| **Mobile Number** | 10 to 15 numeric digits | `Mobile number must contain 10 to 15 numeric digits.` |
| **Degree** | Non-empty trimmed string | `Degree qualification is required.` |
| **College Name** | Non-empty trimmed string | `University or college name is required.` |
| **Graduation Year** | Integer between 1950 and 2030 | `Graduation year must be between 1950 and 2030.` |

---

## 2. HTTP Error Response Mapping

The platform uses unified error alerts (`ErrorAlert.tsx`) to present structured backend HTTP responses:

- **HTTP 400 Bad Request**: Title `400 — Validation Error`. Displays server-side field validation messages.
- **HTTP 401 Unauthorized**: Title `401 — Authentication Required`. Prompts session re-authentication and clears invalid JWT tokens.
- **HTTP 403 Forbidden**: Title `403 — Access Denied` / `403 — Geographic Scope Restriction`. Displayed when a user attempts out-of-scope record creation or editing.
- **HTTP 422 Unprocessable Entity**: Title `422 — Validation Error`. Maps Pydantic field error details directly to inline `FieldError` tags.
- **HTTP 429 Rate Limit Exceeded**: Title `429 — Rate Limit Exceeded`. Advises user to wait before retrying requests.
- **HTTP 500 Internal Server Error**: Displays sanitized server error message and correlation `request_id`.
