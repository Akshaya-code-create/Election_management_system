# Enrollment Data Quality & Duplicate Detection

## Business Duplicate Detection Strategy

To prevent discarding legitimate voter enrollments, the platform uses a **Soft Duplicate Detection Policy** rather than a hard database unique constraint on mobile numbers.

---

## Candidate Indicators

1. **Normalized Mobile Number**: Stripped of formatting spaces/dashes/prefixes matched against existing records in the same election context.
2. **Full Name + DOB + District ID**: Matching identity combination within the same election and district context.

---

## DataQualityIssue Deduplication

When a candidate duplicate is detected:
1. The record is flagged with `is_possible_duplicate = True` and assigned `duplicate_reason`.
2. The initial QC status defaults to `FLAGGED`.
3. Before inserting a `DataQualityIssue` row, `DuplicateDetectionService` checks if an open issue with `issue_type="POSSIBLE_DUPLICATE"` already exists for that enrollment record.
4. If an open issue exists, no duplicate `DataQualityIssue` is created, eliminating noise in QC queues.
