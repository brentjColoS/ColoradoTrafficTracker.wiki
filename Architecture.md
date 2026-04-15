# Architecture

## Quick mental model (plain English)

Think of this system as a pipeline:

1. `routes-service` defines what to watch.
2. `ingest-service` polls upstream traffic data and writes normalized live plus archival history.
3. `api-service` reads those snapshots, views, and reference tables to return stable query, map, and analytics responses.
4. `/dashboard/` consumes those query endpoints for human-friendly visualization.

## System overview

Colorado Traffic Tracker is a multi-module Java monorepo built as a production-style data platform:

1. `routes-service` defines corridor boundaries.
2. `ingest-service` polls external APIs on a schedule.
3. `api-service` exposes stored snapshots through read endpoints.
4. PostgreSQL/TimescaleDB stores corridor reference data, live snapshots, archived history, normalized incidents, and analytics views.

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
- Computes aggregate speed metrics, percentile summaries, and corridor-filtered incidents.
- Enriches incident references with travel direction, nearest mile marker, labels, and centroid coordinates.
- Persists live snapshots, normalized incidents, corridor metadata, and retention-driven archival history.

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
- health indicators for ingest gap, quota pressure, and Timescale optimization status.

### api-service

Responsibility:
- Consumer-facing read API and dashboard host.

Key behavior:
- Serves latest/history/corridors/anomalies/forecast traffic endpoints.
- Serves GeoJSON-style map endpoints for corridors and incidents.
- Serves analytics endpoints backed by hourly rollups and hotspot views.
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
- `source_mode`
- `speed_sample_count`
- `speed_stddev`
- `p10_speed`
- `p50_speed`
- `p90_speed`
- `incident_count`
- `incidents_json`
- `polled_at`
- `ingested_at`

### `traffic_incident`

Normalized incident records linked to the parent sample for relational querying and retention workflows.

- `travel_direction`
- `closest_mile_marker`
- `location_label`
- `centroid_lat`
- `centroid_lon`

### `corridor_ref`

Stable corridor reference data used by ingest and map responses.

- corridor code and display name
- road number and default directions
- bbox and center point
- optional corridor geometry
- geometry source and geometry update timestamp

### Historical and analytics views

- `traffic_sample_all`: unions live and archived sample history
- `traffic_incident_all`: unions live and archived incident history
- `traffic_corridor_hourly_rollup`: hourly corridor rollups for analytics
- `traffic_incident_hotspot`: hotspot summaries grouped by corridor, direction, and mile-marker band

In plain terms:
- `traffic_sample` is the live snapshot table with richer statistics.
- `traffic_incident` stores incident details in queryable rows.
- `traffic_*_all` views make live and archived history analyzable together.
- `corridor_ref` plus incident mile-marker fields make the data easier to read and map.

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
- `TRAFFIC_TILE_QUOTA_TARGET_DAILY_REQUESTS`
- `TRAFFIC_TILE_QUOTA_ADAPTIVE_CAP_DAILY_REQUESTS`
- `TRAFFIC_TILE_QUOTA_HARD_STOP_DAILY_REQUESTS`
- `TRAFFIC_RETENTION_*`
- `TRAFFIC_OBS_*`
- `TRAFFIC_TIMESERIES_*`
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
- Newest live samples can be fresh but still have `null` speed metrics when upstream data is incomplete.
- Timescale-specific optimizations are opportunistic: health now reports a degraded status when hypertables, compression, or continuous aggregates are skipped.
- Forecasting and anomaly detection are intentionally lightweight first models.
- Dashboard is intentionally simple and API-key driven for portfolio clarity.

## Next directions

- Add richer corridor geometry and true roadway-aligned mile marker coverage.
- Add cloud deployment manifests and environment guides.
- Add deeper end-to-end and UI test coverage.
- Add SLO-oriented operational documentation.
