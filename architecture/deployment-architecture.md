# 5. Deployment & Infrastructure Architecture

## 5.1 Overview & Containerization Topology

The **Deployment & Infrastructure Architecture** specifies the physical and logical container environment. The application is packaged as a **Modular Monolith** using Docker and Docker Compose for development and staging environments, with a production-ready infrastructure path.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   DEPLOYMENT NETWORK ISOLATION                          │
├─────────────────────────────────────────────────────────────────────────┤
│ [ Public Internet ]                                                     │
│       │                                                                 │
│       ▼ (Port 443 HTTPS Only)                                           │
│ ┌─────────────── DMZ Subnet (frontend-net) ───────────────────────────┐ │
│ │  Nginx Reverse Proxy & WAF Container                                │ │
│ └───────┬─────────────────────────────────────────────────────────────┘ │
│         │ (Port 8000 Internal Proxy)                                    │
│ ┌───────▼────── App Subnet (backend-net) ─────────────────────────────┐ │
│ │  FastAPI Container  │  Celery Worker Container  │  Redis Container  │ │
│ └───────┬─────────────────────────────────────────────────────────────┘ │
│         │ (Port 5432 Internal DB Traffic)                               │
│ ┌───────▼────── Data Subnet (db-net - Isolated) ──────────────────────┐ │
│ │  PostgreSQL 16 + PostGIS 3.4 Container (NO PUBLIC IP/PORTS EXPOSED) │ │
│ └─────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5.2 Deployment & Network Architecture Diagram (Diagram E)

```mermaid
flowchart TD
    subgraph Internet["Public Internet"]
        Users["Users / Admins / Field Staff"]
    end

    subgraph HostServer["Production Docker Host / VPC Infrastructure"]
        subgraph DMZNet["DMZ Network (frontend-net)"]
            Nginx["Nginx Reverse Proxy & WAF Container\nPorts 80 -> 443 Redirect\nSSL / TLS Termination"]
        end

        subgraph BackendNet["Application Network (backend-net)"]
            FastAPI["FastAPI Backend Container\n(Uvicorn Multi-Worker, Python 3.12)"]
            Celery["Celery Task Worker Container\n(Background CSV & Aggregation Jobs)"]
            Redis["Redis 7 Container\n(Session Store, Cache, Celery Broker)"]
            Prometheus["Prometheus Monitoring Container\n(Scrapes /metrics)"]
            Grafana["Grafana Dashboard Container\n(Alerting & Operational Visualization)"]
        end

        subgraph DBNet["Data Network (db-net - Isolated)"]
            PostgreSQL[("PostgreSQL 16 + PostGIS 3.4 Container\n(PostGIS Vector Extension, RLS Enabled)\n*NO EXTERNAL PORTS PUBLISHED*")]
            DBBackup["WAL-G / Backup Sidecar\n(Encrypted Snapshot Engine)"]
        end

        subgraph VolumeStorage["Persistent Docker Storage Volumes"]
            StaticVol[("Static Web Assets Volume")]
            PgDataVol[("PostgreSQL Data Volume")]
            RedisDataVol[("Redis Persistence Volume")]
            AuditDataVol[("Encrypted Audit Logs Volume")]
        end
    end

    Users -->|HTTPS :443| Nginx
    Nginx -->|Proxy Pass :8000| FastAPI
    Nginx -->|Static Assets| StaticVol
    FastAPI -->|DB Pool :5432| PostgreSQL
    FastAPI -->|Cache & Broker :6379| Redis
    Celery -->|Fetch Tasks| Redis
    Celery -->|Read / Write| PostgreSQL
    Prometheus -->|Scrape Metrics| FastAPI
    Prometheus -->|Scrape Metrics| PostgreSQL
    Grafana -->|Query Dashboard| Prometheus
    PostgreSQL --> PgDataVol
    DBBackup --> PgDataVol
    Redis --> RedisDataVol
    PostgreSQL --> DBNet
```

---

## 5.3 Nginx Reverse Proxy Configuration & Security Headers

Nginx acts as the primary gateway and SSL termination point.

### Security Configurations
- **HSTS**: `Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;`
- **Clickjacking Protection**: `X-Frame-Options "DENY" always;`
- **Content Type Protection**: `X-Content-Type-Options "nosniff" always;`
- **Content Security Policy (CSP)**: Strict policy allowing execution of trusted bundles only.
- **Rate Limiting**: `limit_req_zone $binary_remote_addr zone=api_limit:10m rate=30r/s;`

---

## 5.4 Backup & Disaster Recovery Strategy (Diagram L)

The backup strategy guarantees **Recovery Time Objective (RTO) < 1 Hour** and **Recovery Point Objective (RPO) < 5 Minutes**.

```mermaid
flowchart TD
    subgraph PrimaryDB["Primary PostgreSQL Database"]
        WAL["Write-Ahead Logs (WAL)"]
        DatabaseData["Production Data Volumes"]
    end

    subgraph BackupEngine["Backup Engine & Sidecar"]
        WALG["WAL-G Archiver Sidecar"]
        Encrypter["AES-256 GPG Encryption Engine"]
        DailyDump["Daily Full pg_dump Snapshot"]
    end

    subgraph SecureStorage["Encrypted Remote Storage"]
        S3Bucket[("AWS S3 / Encrypted Offsite Bucket\n(Immutable / Object Lock Enabled)")]
    end

    subgraph DRRecovery["Disaster Recovery Process"]
        RestoreTrigger["Disaster Event Triggered"]
        PullSnapshot["1. Download Base Snapshot"]
        ReplayWAL["2. Replay WAL Logs (PITR)"]
        PromoteDR["3. Promote DR Standby DB"]
    end

    WAL --> WALG
    DatabaseData --> DailyDump
    WALG --> Encrypter
    DailyDump --> Encrypter
    Encrypter -->|Continuous WAL Archive (5 min)| S3Bucket
    Encrypter -->|Daily Base Backup (02:00 AM)| S3Bucket

    S3Bucket --> PullSnapshot
    RestoreTrigger --> PullSnapshot
    PullSnapshot --> ReplayWAL
    ReplayWAL --> PromoteDR
```

### Recovery Procedures
1. **Continuous Archiving**: Continuous WAL (Write-Ahead Log) archiving via `WAL-G` every 5 minutes to encrypted cloud object storage.
2. **Daily Base Backups**: Daily automated full database dumps taken at 02:00 AM UTC.
3. **Point-In-Time Recovery (PITR)**: Enables restoring database state to any exact second within the last 30 days.

---

## 5.5 Prometheus & Grafana Monitoring

### Monitored Metrics
- **HTTP Metrics**: Requests per second, 4xx/5xx error rates, endpoint latency histograms ($p_{50}, p_{90}, p_{99}$).
- **Database Metrics**: Active connection pool count, slow queries (>500ms), lock wait duration, cache hit ratio.
- **System Metrics**: CPU utilization, Memory usage, Disk IOPS, Celery queue depth.
- **Security Metrics**: Failed login rate, rate limit trigger count, unauthorized scope access attempts.
