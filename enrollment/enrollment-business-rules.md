# Enrollment Business Rules & Workflow Lifecycle

## QC State Machine Transitions

```
[SUBMITTED]
     │
     ▼
[PENDING_QC] ───────────────► [FLAGGED]
     │                            │
     ├──────────────────────┐     │
     ▼                      ▼     ▼
 [VERIFIED]             [REJECTED]
```

### Transition Matrix

| From State | Allowed Target States | Condition / Rule |
| :--- | :--- | :--- |
| `SUBMITTED` | `PENDING_QC`, `FLAGGED` | Initial state upon submission. If duplicate detected, defaults to `FLAGGED`. |
| `PENDING_QC` | `VERIFIED`, `FLAGGED`, `REJECTED` | Standard QC inspection path. |
| `FLAGGED` | `VERIFIED`, `REJECTED`, `PENDING_QC` | Mandatory `review_reason` required when moving to `FLAGGED` or `REJECTED`. |
| `VERIFIED` | `FLAGGED` | Re-opening verified record for audit inspection. Direct `REJECTED` transition forbidden. |
| `REJECTED` | `PENDING_QC` | Re-evaluating rejected record requires resetting state to `PENDING_QC` first. |

---

## Validation Rules

1. **Voter Full Name**: Minimum 2 characters, non-empty.
2. **Date of Birth**: Past date only (cannot be today or future).
3. **Graduation Year**: Must be between 1950 and 2030.
4. **Geographic Consistency**: Must satisfy 5-tier parent relationship (`Village` $\in$ `Mandal` $\in$ `Constituency` $\in$ `District` $\in$ `State`).
5. **Mobile Number**: Standardized numeric contact string.
