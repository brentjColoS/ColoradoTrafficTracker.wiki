# Architecture

## Quick mental model (plain English)

Think of this system as a pipeline:

1. `routes-service` defines what to watch.
2. `ingest-service` polls upstream traffic data and writes normalized snapshots.
3. `api-service` reads those snapshots and returns stable query responses.
4. `/dashboard/` consumes those query endpoints for human-friendly visualization.

## System overview

Colorado Traffic Tracker is a multi-module Java monorepo built as a production-style data platform:

1. `routes-service` defines corridor boundaries.
2. `ingest-service` polls external APIs on a schedule.
3. `api-service` exposes stored snapshots through read endpoints.
4. PostgreSQL/TimescaleDB stores traffic snapshots and normalized incidents.

Design intent: clear service boundaries so each module can be understood, tested, and operated independently.

## Service boundaries

### routes-service

Responsibility:
- Source of truth for configured corridors.

Key behavior:
- Serves static corridor list from config (`routes.corridors`).
- Endpoint: `GET /routes/corridors`.

### ingest-service

Responsibility:
- Ingestion, transformation, and persistence.

Key behavior:
- Scheduled poll (`traffic.pollSeconds`).
- Fetches corridor list from `routes-service`.
- Calls TomTom traffic and routing APIs.
- Computes aggregate speed metrics and corridor-filtered incidents.
- Persists snapshots and incident records.

Ingestion modes:
- `point`: sample route points and aggregate values.
- `tile`: read vector tiles for broader coverage with quota-aware behavior.

Resilience patterns:
- timeout and retry with backoff,
- graceful fallback on upstream errors,
- route geometry caching to reduce repeated work.

Observability patterns:
- poll and corridor metrics,
- correlation-friendly logging context,
- health indicators for ingest gap and quota pressure.

### api-service

Responsibility:
- Consumer-facing read API and dashboard host.

Key behavior:
- Serves latest/history/corridors/anomalies/forecast traffic endpoints.
- Applies API key auth, per-minute rate limiting, and response caching.
- Serves `/dashboard/` static UI for manual exploration.

## Data model

### `traffic_sample`

- `id`
- `corridor`
- `avg_current_speed`
- `avg_freeflow_speed`
- `min_current_speed`
- `confidence`
- `incidents_json`
- `polled_at`

### `traffic_incident`

Normalized incident records linked to the parent sample for relational querying and retention workflows.

In plain terms:
- `traffic_sample` is the time-series snapshot table.
- `traffic_incident` stores incident details in queryable rows.

## Runtime topology

```text
TomTom APIs ---> ingest-service ---> PostgreSQL/TimescaleDB ---> api-service clients
                   ^
                   |
             routes-service
```

## Configuration model

Primary runtime knobs are env-driven:

- `TOMTOM_API_KEY`
- `TRAFFIC_MODE`
- `TRAFFIC_TILE_ZOOM`
- `TRAFFIC_TILE_CONCURRENCY`
- `TRAFFIC_TILE_ROUTE_BUFFER_METERS`
- `TRAFFIC_RETENTION_*`
- `TRAFFIC_OBS_*`
- `API_SECURITY_*`
- `API_RATE_LIMIT_*`
- `SPRING_DATASOURCE_*`
- `ROUTES_BASE_URL`

Defaults are documented in `.env.example`.

## Deployment model

Default path:
- `docker-compose.yml` starts DB + all services.

Ports:
- `api-service`: `8080`
- `routes-service`: `8081`
- `ingest-service`: `8082`
- DB: `5432` (via `PGHOST_PORT`)

## Current tradeoffs

- Upstream API quality and quotas remain external constraints.
- Forecasting and anomaly detection are intentionally lightweight first models.
- Dashboard is intentionally simple and API-key driven for portfolio clarity.

## Next directions

- Expand comparative/historical analytics endpoints.
- Add cloud deployment manifests and environment guides.
- Add deeper end-to-end and UI test coverage.
- Add SLO-oriented operational documentation.
