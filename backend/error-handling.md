# Error Handling & Exception Management

## Overview

The platform implements centralized, production-safe exception handling. API responses sanitize all internal technical details, SQL queries, database credentials, file paths, and stack traces to prevent security disclosures.

---

## Standard Error Response Format

All error responses strictly adhere to the following JSON structure:

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Election with ID 'c1a2b3c4-...' was not found.",
    "request_id": "8f3b2a1c-9e4d-4a1b-8c2e-3f5a7b9d1e2f"
  }
}
```

### Error Fields

- **`code`**: Machine-readable error identifier (e.g., `NOT_FOUND`, `VALIDATION_ERROR`, `RATE_LIMIT_EXCEEDED`, `INTERNAL_SERVER_ERROR`).
- **`message`**: Clean, user-friendly explanation of the error.
- **`request_id`**: Correlation ID generated for the request, allowing support engineers to locate the server-side log entry.

---

## HTTP Status Code Mapping

| Status Code | Error Code | Description |
| :--- | :--- | :--- |
| `400 Bad Request` | `BAD_REQUEST` | Malformed request syntax or parameters. |
| `404 Not Found` | `NOT_FOUND` | Requested entity UUID or resource does not exist. |
| `422 Unprocessable Entity` | `VALIDATION_ERROR` | Request parameter failed Pydantic validation (e.g. invalid UUID format). |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Client exceeded rate-limiting thresholds. |
| `500 Internal Server Error` | `INTERNAL_SERVER_ERROR` | Unexpected server failure. Details logged server-side with correlation ID. |

---

## Server-Side Logging Policy

Raw exceptions and tracebacks are logged **server-side only** using structured JSON formatting. Passwords, secrets, JWT tokens, and credentials are automatically redacted before log output.
