# API Reference

## How to read this page

- `routes-service` tells you what corridors exist.
- `api-service` provides query endpoints over stored data.
- `ingest-service` is the writer and operational component.

## Base URLs (local defaults)

- `api-service`: `http://localhost:8080`
- `routes-service`: `http://localhost:8081`
- `ingest-service`: `http://localhost:8082`

## Authentication model

Most `api-service` endpoints require an API key header:

```http
X-API-Key: your_key_here
```

Public endpoints:
- `GET /api/traffic/health`
- `GET /dashboard/`
- `GET /actuator/health`
- `GET /actuator/info`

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

### GET `/api/traffic/latest?corridor={name}`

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

### GET `/api/traffic/history?corridor={name}&windowMinutes=180&limit=120`

Returns recent sample history for a corridor.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/history?corridor=I25&windowMinutes=180&limit=120"
```

Status codes:
- `200 OK`
- `400 Bad Request` for invalid ranges
- `401 Unauthorized`

### GET `/api/traffic/corridors`

Returns distinct corridor names seen in stored samples.

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/corridors"
```

Status codes:
- `200 OK`
- `401 Unauthorized`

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

### GET `/api/traffic/health`

Simple liveness endpoint.

```bash
curl "http://localhost:8080/api/traffic/health"
```

Status codes:
- `200 OK`

### GET `/dashboard/`

Serves a browser dashboard that calls protected APIs using an API key entered in-page.

```text
http://localhost:8080/dashboard/
```

Status codes:
- `200 OK`

## Actuator endpoints

Actuator is enabled for operational checks. Common examples:

```bash
curl "http://localhost:8082/actuator/health"
curl "http://localhost:8082/actuator/metrics"
```

## Error handling conventions

- Validation failures return `400`.
- Unknown corridor data returns `404` for `latest`.
- Missing/invalid API key returns `401` on protected routes.
- Rate-limit breaches return `429`.
