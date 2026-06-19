# Architecture

## Quick mental model (plain English)

Think of this system as a pipeline:

1. `routes-service` defines what to watch.
2. `ingest-service` polls upstream traffic data and writes normalized live plus archival history.
3. `api-service` reads those snapshots, views, and reference tables to return stable query, map, and analytics responses.
4. `/dashboard/` consumes those query endpoints plus zone history and provider-status data for human-friendly visualization.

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
- Computes aggregate speed metrics, percentile summaries, localized slowdown notes, per-zone summaries, and corridor-filtered incidents.
- Enriches incident references with travel direction, nearest mile marker, labels, and centroid coordinates.
- Recalibrates recent incident mile-marker metadata on startup when configured, using route geometry and corridor anchors.
- Persists live snapshots, normalized incidents, corridor metadata, speed-zone samples, and retention-driven archival history.

Ingestion modes:
- `point`: sample route points and aggregate values.
- `tile`: read vector tiles for broader coverage with quota-aware behavior. This is the default path on `main`.

Resilience patterns:
- timeout and retry with backoff,
- graceful fallback on upstream errors,
- route geometry caching to reduce repeated work.

Observability patterns:
- poll and corridor metrics,
- correlation-friendly logging context,
- health indicators for ingest gap, quota pressure, provider status, and Timescale optimization status.

### api-service

Responsibility:
- Consumer-facing read API and dashboard host.

Key behavior:
- Serves latest/history/corridors/anomalies/forecast traffic endpoints.
- Serves speed-zone history and dashboard summary endpoints.
- Serves GeoJSON-style map endpoints for corridors and incidents.
- Serves analytics endpoints backed by hourly rollups and hotspot views.
- Applies API key auth, per-minute rate limiting, and response caching.
- Serves `/dashboard/` static UI for manual exploration and `/dashboard-api/**` when public dashboard data is enabled.
- The dashboard corridor road signs use same-canvas SVG assets with shared dimensions and sign bounds so the I-25 and I-70 sign presentation stays consistent across Chromium, Firefox, and Safari/WebKit.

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
- `speed_state_signature`
- `semantic_flow_signature`
- `localized_slowdown`
- `localized_slowdown_note`
- `polled_at`
- `ingested_at`

### `traffic_incident`

Normalized incident records linked to the parent sample for relational querying and retention workflows.

- `travel_direction`
- `closest_mile_marker`
- `mile_marker_method`
- `mile_marker_confidence`
- `distance_to_corridor_meters`
- `location_label`
- `centroid_lat`
- `centroid_lon`

### `corridor_ref`

Stable corridor reference data used by ingest and map responses.

- corridor code and display name
- road number and default directions
- bbox and center point
- optional corridor geometry
- mile-marker anchors and configured snap distance
- geometry source and geometry update timestamp

### `traffic_speed_zone_sample`

Per-poll summaries for posted-speed sections within each corridor.

- `zone_key`
- `zone_order`
- `zone_label`
- `start_mile_marker`
- `end_mile_marker`
- `posted_speed_mph`
- `avg_current_speed`
- `min_current_speed`
- `p10_speed`
- `p50_speed`
- `p90_speed`
- `speed_sample_count`
- `speed_state_signature`
- `polled_at`

### Historical and analytics views

- `traffic_sample_all`: unions live and archived sample history
- `traffic_incident_all`: unions live and archived incident history
- `traffic_corridor_hourly_rollup`: hourly corridor rollups for analytics
- `traffic_incident_hotspot`: hotspot summaries grouped by corridor, direction, and mile-marker band
- `mile-marker coverage API`: read-side assessment of incident resolution method, confidence, and off-corridor rates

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
- `TRAFFIC_POLL_SECONDS`
- `TRAFFIC_TILE_QUOTA_TARGET_DAILY_REQUESTS`
- `TRAFFIC_TILE_QUOTA_ADAPTIVE_CAP_DAILY_REQUESTS`
- `TRAFFIC_TILE_QUOTA_HARD_STOP_DAILY_REQUESTS`
- `TRAFFIC_RETENTION_*`
- `TRAFFIC_OBS_*`
- `TRAFFIC_TIMESERIES_*`
- `API_SECURITY_*`
- `API_RATE_LIMIT_*`
- `DASHBOARD_PUBLIC_DATA_ENABLED`
- `SPRING_DATASOURCE_*`
- `ROUTES_BASE_URL`

Defaults are documented in `.env.example`.
Current checked-in local defaults are `tile` mode, `60s` polling, `z11`, and `45k/day` tile guardrails.

## Deployment model

Default path:
- `docker-compose.yml` starts DB + all services.
- Optional browser-safe local HTTPS runs through the Compose `https` profile and local nginx proxy.
- Cloud VPS deployment uses `.env.cloud.example`, Caddy, and the systemd unit in `deploy/systemd/`.
- The public portfolio deployment runs this VPS shape at `https://coloradotraffictracker.net/dashboard/`, with GoDaddy DNS pointing at the Hetzner server and Caddy handling HTTPS/root redirect.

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
- Dashboard is intentionally simple, with public local `/dashboard-api/**` access enabled by default in Compose for easy browser use.
- Semantic signatures are persisted for observability, but zone history and localized slowdown notes are the more reliable user-facing signals today.

## Next directions

- Improve roadway-aligned mile-marker coverage with richer anchors and validation data.
- Add deeper end-to-end and UI test coverage.
- Add SLO-oriented operational documentation.
