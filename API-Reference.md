# API Reference

## How to read this page

- `routes-service` tells you what corridors exist.
- `api-service` provides query endpoints over stored data.
- `ingest-service` is the writer and operational component.

## Base URLs (local defaults)

- `api-service`: `http://localhost:8080`
- `routes-service`: `http://localhost:8081`
- `ingest-service`: `http://localhost:8082`

## Public dashboard URL

The hosted portfolio dashboard is available at:

```text
https://coloradotraffictracker.net/dashboard/
```

The public deployment exposes the dashboard and `/dashboard-api/**` read surface.
Protected `/api/**` routes still require `X-API-Key`.

## Authentication model

Most `api-service` endpoints require an API key header:

```http
X-API-Key: your_key_here
```

Public endpoints:
- `GET /api/traffic/health`
- `GET /dashboard/`
- `GET /dashboard-api/**` when `DASHBOARD_PUBLIC_DATA_ENABLED=true` (this is the default local Compose setting)
- `GET /actuator/health` and `GET /actuator/info` on `api-service`
- `GET /actuator/health` and `GET /actuator/metrics` on `ingest-service`

In plain terms:
- If you forget `X-API-Key`, protected endpoints will return `401 Unauthorized`.

## routes-service

### GET `/routes/corridors`

Returns configured corridor definitions.

```bash
curl "http://localhost:8081/routes/corridors"
```

Status codes:
- `200 OK`

## api-service

### GET `/api/traffic/latest?corridor={name}&preferUsable=false`

Returns the newest persisted sample for one corridor.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/latest?corridor=I25"
```

Status codes:
- `200 OK` when data exists
- `400 Bad Request` when corridor is blank
- `404 Not Found` when that corridor has no saved sample yet
- `401 Unauthorized` when API key is missing/invalid

Notes:
- A `200 OK` sample can still contain `null` speed fields when the newest poll completed without usable speed data.
- In that case, check `http://localhost:8082/actuator/health` for `ingestionGap` details before assuming the local runtime is broken.
- Set `preferUsable=true` when a caller prefers the newest non-null speed sample, with fallback to the absolute latest sample if no usable one exists.

### GET `/api/traffic/history?corridor={name}&windowMinutes=180&limit=120&preferUsable=false`

Returns recent sample history for a corridor.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/history?corridor=I25&windowMinutes=180&limit=120"
```

Status codes:
- `200 OK`
- `400 Bad Request` for invalid ranges
- `401 Unauthorized`

Notes:
- Set `preferUsable=true` to filter the returned history window to samples with usable speed values.

### GET `/api/traffic/zones/history?corridor={name}&windowMinutes=180&limit=240`

Returns recent speed-zone history for a corridor.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/zones/history?corridor=I25&windowMinutes=120&limit=240"
```

Status codes:
- `200 OK`
- `400 Bad Request` for invalid ranges
- `401 Unauthorized`

Notes:
- Each item is a posted-speed corridor zone sample derived from the same persisted poll as the corridor headline sample.
- Use this when the corridor average looks smooth but you want to see whether individual zones are moving.

### GET `/api/traffic/corridors`

Returns distinct corridor names seen in stored samples.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/corridors"
```

Status codes:
- `200 OK`
- `401 Unauthorized`

### GET `/api/traffic/map/corridors`

Returns corridor features as a GeoJSON-style feature collection.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/map/corridors"
```

Notes:
- Each feature includes corridor metadata plus the latest stored sample fields when available.
- Corridor geometry falls back to bbox-derived lines when richer geometry has not been configured yet.

### GET `/api/traffic/map/incidents?corridor={name?}&windowMinutes=180&limit=250`

Returns recent incidents as a GeoJSON-style feature collection.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/map/incidents?corridor=I25&windowMinutes=180&limit=250"
```

Status codes:
- `200 OK`
- `400 Bad Request` for invalid ranges
- `401 Unauthorized`

Notes:
- `corridor` is optional; omit it to fetch incidents across all tracked corridors.
- Incident properties are designed to be human-friendly and map-friendly at the same time: corridor, travel direction, nearest mile marker, and `locationLabel`.

### GET `/api/traffic/anomalies?corridor={name}&windowMinutes=180&baselineMinutes=1440&zThreshold=2.0`

Runs baseline z-score anomaly detection for recent low-speed events.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/anomalies?corridor=I25&windowMinutes=180&baselineMinutes=1440&zThreshold=2.0"
```

Status codes:
- `200 OK`
- `400 Bad Request` for invalid parameters
- `401 Unauthorized`

Notes:
- When there are not enough baseline samples yet, the endpoint returns `200 OK` with an empty anomaly list and a `note` field that explains why.

### GET `/api/traffic/forecast?corridor={name}&horizonMinutes=60&windowMinutes=720&stepMinutes=15`

Generates short-horizon speed projections using a local linear trend model.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/forecast?corridor=I25&horizonMinutes=60&windowMinutes=720&stepMinutes=15"
```

Status codes:
- `200 OK`
- `400 Bad Request` for invalid ranges
- `401 Unauthorized`

Notes:
- When there are not enough non-null source samples yet, the endpoint returns `200 OK` with an empty prediction list and a `note` field that explains why.

### GET `/api/traffic/analytics/corridors?windowHours=168&preferUsable=false`

Returns corridor summary rollups over the requested history window.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/analytics/corridors?windowHours=168"
```

Status codes:
- `200 OK`
- `400 Bad Request` for invalid ranges
- `401 Unauthorized`

Notes:
- The response is backed by the hourly rollup view, not only the live `traffic_sample` table.
- Summary fields include bucket count, sample count, average speed, minimum speed, and total incidents.
- Set `preferUsable=true` to summarize only rollup rows that have usable speed values.

### GET `/api/traffic/analytics/trends?corridor={name}&windowHours=168&limit=168&preferUsable=false`

Returns chronological corridor trend buckets for the requested window.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/analytics/trends?corridor=I25&windowHours=168&limit=168"
```

Status codes:
- `200 OK`
- `400 Bad Request` for invalid ranges
- `401 Unauthorized`

Notes:
- Buckets are returned in UTC-backed timestamps.
- Trend fields include average speed, freeflow speed, confidence, percentile speeds, total incidents, and archived sample count.
- Set `preferUsable=true` to return only trend buckets with usable speed values.

### GET `/api/traffic/analytics/hotspots?corridor={name?}&windowHours=168&limit=20`

Returns incident hotspots grouped by corridor, direction, and nearest mile-marker band.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/analytics/hotspots?corridor=I25&windowHours=168&limit=20"
```

Status codes:
- `200 OK`
- `400 Bad Request` for invalid ranges
- `401 Unauthorized`

Notes:
- `corridor` is optional.
- Hotspot labels follow the same human-reference pattern used elsewhere: corridor + direction + nearest mile marker.

### GET `/api/traffic/analytics/mile-marker-coverage?windowHours=168`

Returns corridor-by-corridor quality signals for incident mile-marker resolution.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/analytics/mile-marker-coverage?windowHours=168"
```

Status codes:
- `200 OK`
- `400 Bad Request` for invalid ranges
- `401 Unauthorized`

Notes:
- The response includes configured start/end markers, anchor count, recent incident count, resolved/unresolved counts, high-confidence counts, method breakdowns, average distance-to-corridor, and a `qualityState`.
- This endpoint is useful after route geometry or anchor changes because it shows whether incidents are resolving through anchors, range interpolation, direction-only fallback, or off-corridor classification.

### GET `/api/traffic/health`

Simple liveness endpoint.

```bash
curl "http://localhost:8080/api/traffic/health"
```

Status codes:
- `200 OK`

### GET `/api/traffic/summary?corridor={name}&windowHours=168&recentIncidentWindowMinutes=720&preferUsable=true`

Returns the dashboard summary model for one corridor.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/summary?corridor=I70&windowHours=168&recentIncidentWindowMinutes=180&preferUsable=true"
```

Status codes:
- `200 OK`
- `400 Bad Request`
- `401 Unauthorized`

Notes:
- Includes provider status, latest sample, corridor summary, stagnation assessment, top hotspot, and dashboard notes.
- This is the same data shape used by `/dashboard-api/traffic/summary`.

### GET `/dashboard/`

Serves a browser dashboard over your local traffic data.

```text
http://localhost:8080/dashboard/
```

Notes:
- In the default local Compose setup, `/dashboard-api/**` is public, so the dashboard works without entering an API key in the page.
- If you set `DASHBOARD_PUBLIC_DATA_ENABLED=false`, the page still loads but its data calls require the protected `/api/**` surface through your own tooling or proxy.
- Corridor sign art is served as pre-rendered same-canvas dashboard assets so the I-25 and I-70 signs keep matching layout, shield alignment, rounded corners, and color-shift effects across browser rendering engines.

### GET `/dashboard-api/system/provider-status`

Returns the latest provider-guard status used by the dashboard.

```bash
curl "http://localhost:8080/dashboard-api/system/provider-status"
```

Status codes:
- `200 OK`

Notes:
- Public only when `DASHBOARD_PUBLIC_DATA_ENABLED=true`.
- Useful for quickly distinguishing stale provider state from a local UI issue.

### GET `/api/system/provider-status`

Returns the same provider-guard status as the dashboard endpoint, but on the protected API surface.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/system/provider-status"
```

Status codes:
- `200 OK`
- `401 Unauthorized`

## Actuator endpoints

Actuator is enabled for operational checks. Common examples:

```bash
curl "http://localhost:8082/actuator/health"
curl "http://localhost:8082/actuator/metrics"
curl "http://localhost:8080/actuator/health"
curl "http://localhost:8080/actuator/info"
```

Health interpretation notes:
- `ingestionGap=DEGRADED` usually means the newest sample is fresh but lacked usable speed data.
- `timeseriesOptimization=DEGRADED` means Timescale-specific optimizations were attempted but some steps were skipped; this is informative rather than a startup failure.

## Error handling conventions

- Validation failures return `400`.
- Unknown corridor data returns `404` for `latest`.
- Missing/invalid API key returns `401` on protected routes.
- Rate-limit breaches return `429`.
