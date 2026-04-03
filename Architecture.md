# Architecture

## Quick Mental Model (Plain English)

Think of this system as a simple pipeline:

1. `routes-service` says **what corridors to watch**.
2. `ingest-service` asks external APIs for live traffic and **writes snapshots**.
3. `api-service` reads those snapshots and **returns clean responses**.

If one piece is down, the others still have clear responsibilities and are easier to debug.

## System Overview

Colorado Traffic Tracker is a multi-module Java monorepo built as a production-style traffic data pipeline:

1. `routes-service` defines corridor boundaries.
2. `ingest-service` polls external traffic data on a schedule.
3. `api-service` exposes stored snapshots through a query API.
4. PostgreSQL/TimescaleDB stores normalized `traffic_sample` records.

The design goal is separation of concerns: each service has one primary job.

## Service Boundaries

### routes-service

Responsibility:
- Source of truth for configured corridors.

Key behavior:
- Serves static corridor list from config (`routes.corridors`).
- Endpoint: `GET /routes/corridors`.

In plain terms:
- This is the "route list" service. It tells the poller what to monitor.

### ingest-service

Responsibility:
- Core ingestion and transformation engine.

Key behavior:
- Scheduled poll (`traffic.pollSeconds`).
- Pulls corridor list from `routes-service`.
- Calls TomTom traffic/routing APIs.
- Computes aggregate speed metrics and corridor-filtered incidents.
- Persists snapshot rows to `traffic_sample`.

Ingestion modes:
- `point`: sample route points and aggregate traffic values.
- `tile`: read vector tiles for broader corridor coverage with quota-aware behavior.

In plain terms:
- This is the "worker" service. It does the heavy lifting and writes fresh data.

Resilience patterns:
- Timeout + retry with backoff for transient faults.
- Graceful fallback if external calls fail.
- Route geometry caching to reduce repeated work.

### api-service

Responsibility:
- Consumer-facing read API.

Key behavior:
- Reads latest sample by corridor from `traffic_sample`.
- Endpoint: `GET /api/traffic/latest?corridor={name}`.

In plain terms:
- This is the "read layer". It gives clients a stable way to fetch results.

## Data Model

Primary table: `traffic_sample`

Fields:
- `id` (generated)
- `corridor`
- `avg_current_speed`
- `avg_freeflow_speed`
- `min_current_speed`
- `confidence`
- `incidents_json` (JSON payload as text)
- `polled_at` (UTC)

In plain terms:
- Each row is a point-in-time snapshot for one corridor.

## Runtime Topology

```text
TomTom APIs ---> ingest-service ---> PostgreSQL/TimescaleDB ---> api-service clients
                   ^
                   |
             routes-service
```

## Configuration Model

Configuration is environment-variable driven:

- `TOMTOM_API_KEY`
- `TRAFFIC_MODE` (`point` or `tile`)
- `TRAFFIC_TILE_ZOOM`
- `TRAFFIC_TILE_CONCURRENCY`
- `TRAFFIC_TILE_ROUTE_BUFFER_METERS`
- `SPRING_DATASOURCE_*`
- `ROUTES_BASE_URL`

Defaults are documented in `.env.example`.

In plain terms:
- You usually do not edit Java code to change runtime behavior; you set environment values.

## Deployment Model

Default deployment path:
- `docker-compose.yml` starts db + all services.

Service ports:
- `api-service`: `8080`
- `routes-service`: `8081`
- `ingest-service`: `8082`
- db: `5432` (via `PGHOST_PORT`)

## Tradeoffs and Assumptions

- External API quality and quotas are provider-constrained.
- Current ingest stores snapshots, not full raw event streams.
- API surface is intentionally small for MVP clarity.

## What This Project Is Intentionally Teaching

- Practical service decomposition
- Real-world API failure handling
- Data pipeline thinking (poll -> transform -> persist -> query)
- Documentation and runbook discipline for maintainability

## Future Directions

- Add historical analytics endpoints
- Add stronger observability (metrics/tracing dashboards)
- Add auth for externally exposed APIs
- Add schema migration tooling (Flyway/Liquibase)
