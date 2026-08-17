# 3. Data Flow Architecture

## 3.1 Overview & Core Principles

The **Data Flow Architecture** governs how data moves securely and efficiently through the platform.

### Key Principles
1. **Asynchronous Ingestion**: Heavy CSV/Excel files are staged and validated asynchronously in background workers, never blocking the main web server thread.
2. **Server-Side Aggregation**: Analytical dashboards fetch pre-aggregated or real-time SQL grouped results; large raw record sets are never transferred to the browser.
3. **Immutable Staging**: Ingested files are validated in staging tables before promoting to primary production tables.
4. **Mandatory Audit Hooks**: Any write, edit, delete, or export action triggers an synchronous audit log entry within the same database transaction boundary.

---

## 3.2 End-to-End System Data Flow (Diagram C)

```mermaid
sequenceDiagram
    autonumber
    actor User as Authenticated User / Admin
    participant Nginx as Nginx Proxy / WAF
    participant FastAPI as FastAPI API Gateway
    participant GeoScope as GeoScope Middleware
    participant Redis as Redis Cache & Queue
    participant Worker as Celery Background Worker
    participant DB as PostgreSQL + PostGIS DB

    User->>Nginx: HTTP Request with Bearer Token & Parameters
    Nginx->>FastAPI: Forward Request (Rate Limit Checked)
    FastAPI->>GeoScope: Validate JWT & Extract Geo-Scope (e.g. AC=12)
    
    alt Read / Analytics Request
        FastAPI->>Redis: Check Cache for Query Hash
        alt Cache Hit
            Redis-->>FastAPI: Return Cached Aggregation / Tree JSON
        else Cache Miss
            GeoScope->>DB: Execute Query with WHERE constituency_id = 12
            DB-->>FastAPI: Return Filtered / Paginated Results
            FastAPI->>Redis: Cache Result with TTL (300s)
        end
        FastAPI-->>User: 200 OK JSON Response
    else Data Write / Ingestion Request
        FastAPI->>GeoScope: Enforce Scope Authorization
        FastAPI->>DB: Store File Metadata & Initial Staging Record
        FastAPI->>Redis: Push Ingestion Task to Celery Queue
        FastAPI-->>User: 202 Accepted (Task ID Returned)
        
        Redis->>Worker: Pick Up Ingestion Job
        Worker->>DB: Validate Data against Booth Hierarchy & Rules
        Worker->>DB: Bulk Insert Valid Records into Operational Tables
        Worker->>DB: Insert Audit Log Entry
        Worker->>Redis: Invalidate Analytics Cache for AC=12
    end
```

---

## 3.3 Large-Scale Data Ingestion Pipeline (Diagram I)

Handling multi-million operational records requires a multi-stage validation and transformation pipeline to ensure data integrity and prevent corrupt or malicious imports.

```mermaid
flowchart TD
    subgraph Stage1["1. File Upload & Ingest"]
        CSVUpload["CSV / Excel File Upload\n(Operator / Admin)"]
        MIMECheck["File Format & MIME Validation\n(.csv, .xlsx, Magic Bytes)"]
        VirusScan["Security & Malware Scan\n(ClamAV / Stream Check)"]
        Checksum["Compute SHA-256 Checksum\n(Duplicate File Detection)"]
    end

    subgraph Stage2["2. Staging & Isolation"]
        StagingDB[("PostgreSQL Staging Table\n(staging_operational_records)")]
        BatchSplitter["Batch Chunking Engine\n(1,000 Rows per Batch)"]
    end

    subgraph Stage3["3. Validation & Quality Rules"]
        HierarchyCheck{"Hierarchy Check:\nValid Booth/Village Code?"}
        RuleValidator{"Data Quality Rules:\nValid Formats, Ranges & Types"}
        Deduplicator{"Duplicate Check:\nRow Hash in DB?"}
    end

    subgraph Stage4["4. Persistence & Audit"]
        ErrorLog[("Staging Error Log Table\n(Quarantined Rows)")]
        ProdDB[("Production Table\n(operational_records)")]
        AuditLog[("Audit Log Table\n(Event Logged)")]
        CacheInvalidation["Invalidate Redis Cache\n(Trigger Metrics Refresh)"]
    end

    CSVUpload --> MIMECheck
    MIMECheck --> VirusScan
    VirusScan --> Checksum
    Checksum -->|File Valid| StagingDB
    StagingDB --> BatchSplitter
    BatchSplitter --> HierarchyCheck
    
    HierarchyCheck -- Invalid Code --> ErrorLog
    HierarchyCheck -- Valid Code --> RuleValidator
    
    RuleValidator -- Failed Rules --> ErrorLog
    RuleValidator -- Passed Rules --> Deduplicator
    
    Deduplicator -- Duplicate Row --> ErrorLog
    Deduplicator -- Unique Row --> ProdDB
    
    ProdDB --> AuditLog
    ProdDB --> CacheInvalidation
```

---

## 3.4 Ingestion Pipeline Stage Breakdown

### Stage 1: File Intake & Security Inspection
- **File Limits**: Maximum 100MB per single file submission.
- **Header & Format Validation**: Enforce strict header column matching and reject unrecognized MIME extensions.
- **Hashing**: Calculate SHA-256 hash of file content to prevent re-processing identical upload files.

### Stage 2: Staging Storage (`staging_operational_records`)
- Uploaded rows are ingested directly into an isolated unconstrained PostgreSQL staging table with JSONB raw payload storage.
- Allows rapid file ingestion without risking production table constraints or locking main tables.

### Stage 3: Validation Engine Rules
- **Foreign Key Check**: Verify `booth_id` exists in `booths` hierarchy table.
- **Range & Type Validation**: Confirm numeric metrics fall within expected political/field ranges.
- **Deduplication**: SHA-256 hash computed per row `(booth_id + timestamp + metric_type + raw_value)`. Duplicates are flagged and moved to `staging_errors`.

### Stage 4: Atomic Production Load & Cache Invalidation
- Batch `COPY` or multi-row `INSERT` into target operational tables inside a single database transaction.
- Update `audit_logs` table with file metadata, total rows processed, passed rows, and failed rows.
- Publish a Redis cache invalidation event targeting the affected geographic scope keys.
