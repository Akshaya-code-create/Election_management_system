# Backend Configuration Guide

## Environment Variables Strategy

The application uses **Pydantic Settings** (`app/core/config.py`) to manage environment configuration. Variables are loaded from system environment variables or a local `.env` file.

> [!IMPORTANT]
> The source repository includes `.env.example` containing safe default placeholders. NEVER commit a real `.env` file containing actual database credentials, JWT secret keys, or API tokens to version control.

---

## Configuration Settings Reference

| Variable Name | Default Value | Description |
| :--- | :--- | :--- |
| `APP_NAME` | `"Election Data Management Platform"` | Application title displayed in OpenAPI docs. |
| `APP_ENV` | `"development"` | Runtime environment (`development`, `staging`, `production`). |
| `DEBUG` | `true` | Enables FastAPI debug modes. |
| `API_V1_PREFIX` | `"/api/v1"` | URL prefix for v1 API router. |
| `POSTGRES_SERVER` | `"localhost"` | PostgreSQL server hostname. |
| `POSTGRES_PORT` | `5432` | PostgreSQL port. |
| `POSTGRES_USER` | `"postgres"` | PostgreSQL database user. |
| `POSTGRES_PASSWORD` | `"postgres"` | PostgreSQL database password. |
| `POSTGRES_DB` | `"election_db"` | Primary PostgreSQL database name. |
| `DB_POOL_SIZE` | `20` | AsyncEngine connection pool size. |
| `DB_MAX_OVERFLOW` | `10` | Maximum overflow connections above pool size. |
| `DB_POOL_TIMEOUT` | `30` | Seconds to wait before timing out connection checkouts. |
| `DB_POOL_RECYCLE` | `1800` | Connection recycling timeout in seconds. |
| `REDIS_HOST` | `"localhost"` | Redis server hostname. |
| `REDIS_PORT` | `6379` | Redis server port. |
| `REDIS_DB` | `0` | Redis database index. |
| `REDIS_PASSWORD` | `""` | Redis authentication password. |
| `REDIS_TIMEOUT` | `2` | Connection timeout in seconds. |
| `CORS_ORIGINS` | `"http://localhost:3000,http://127.0.0.1:3000"` | Comma-separated list of allowed CORS origins. |
| `DEFAULT_PAGE_SIZE` | `20` | Default page size for paginated list APIs. |
| `MAX_PAGE_SIZE` | `100` | Upper limit for `page_size` query parameter. |
| `LOG_LEVEL` | `"INFO"` | Application log verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`). |
