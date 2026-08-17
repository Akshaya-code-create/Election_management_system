# Enrollment Domain Architecture & Overview

## Business Intent

The Enrollment Domain replaces the client's legacy manual spreadsheet workflow with an enterprise-grade, secure, production-quality database and API foundation.

---

## Operations Hierarchy

```
District
   │
   └──► Assembly Constituency
          │
          └──► Coordinator / Agent
                 │
                 └──► Mandal
                        │
                        └──► Village / Town
                               │
                               └──► Graduate / Voter Enrollment Record
                                      │
                                      └──► Quality Control (QC) Review
                                             │
                                             └──► Daily / Constituency / District Summaries
```

---

## Key Capabilities

1. **5-Tier Geographic Hierarchy Consistency**: Enrollment records enforce `state_id`, `district_id`, `constituency_id`, `mandal_id`, `village_id` consistency using database composite foreign key constraints.
2. **Duplicate Detection Engine**: Soft duplicate flagging (`is_possible_duplicate=True`) analyzing mobile numbers, full names, DOB, and election context without discarding data.
3. **Controlled QC Workflow State Machine**: Strict transitions (`SUBMITTED` $\rightarrow$ `PENDING_QC` $\rightarrow$ `VERIFIED` / `FLAGGED` / `REJECTED`).
4. **Attributability**: Every record is tied to the authenticated coordinator/agent UUID who submitted or updated it.
5. **Real-time Aggregation Performance**: Composite indexes enabling sub-millisecond calculation of daily, constituency, and district summary metrics.
