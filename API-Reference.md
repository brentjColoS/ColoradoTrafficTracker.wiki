# API Reference

## How to Read This Page

- `routes-service` tells you what corridors exist.
- `api-service` gives you the latest saved sample for a corridor.
- `ingest-service` is mostly internal; it writes data, it is not a primary public API.

## Base URLs (local default)

- `api-service`: `http://localhost:8080`
- `routes-service`: `http://localhost:8081`
- `ingest-service`: `http://localhost:8082` (internal poller)

## routes-service

### GET `/routes/corridors`

Returns configured corridor definitions.

Example request:

```bash
curl "http://localhost:8081/routes/corridors"
```

Example response:

```json
[
  {
    "name": "I25",
    "bbox": "40.627367,-105.031128,39.700390,-104.970703"
  },
  {
    "name": "I70",
    "bbox": "39.797997,-106.437378,39.492291,-104.963837"
  }
]
```

Status codes:
- `200 OK`

In plain terms:
- If this endpoint fails, ingest has no route list and may skip polling.

## api-service

### GET `/api/traffic/latest?corridor={name}`

Returns the newest persisted traffic sample for the given corridor.

Query params:
- `corridor` (required), for example `I25`.

Example request:

```bash
curl "http://localhost:8080/api/traffic/latest?corridor=I25"
```

Example response:

```json
{
  "id": 412,
  "corridor": "I25",
  "avgCurrentSpeed": 48.2,
  "avgFreeflowSpeed": 63.0,
  "minCurrentSpeed": 27.0,
  "confidence": 0.91,
  "incidentsJson": "{\"incidents\":[{\"properties\":{\"roadNumbers\":[\"I25\"],\"iconCategory\":1,\"delay\":240}}]}",
  "polledAt": "2026-04-03T14:26:50.051247Z"
}
```

Status codes:
- `200 OK` when data exists.
- `400 Bad Request` when `corridor` is missing or blank.
- `404 Not Found` when that corridor has no saved sample yet.

In plain terms:
- `404` usually means "not polled yet" for that corridor, not necessarily a server bug.

### GET `/api/traffic/health`

Simple service health endpoint.

Example request:

```bash
curl "http://localhost:8080/api/traffic/health"
```

Example response:

```text
ok
```

Status codes:
- `200 OK`

## Actuator Endpoints

`routes-service`, `ingest-service`, and `api-service` include Spring Boot Actuator.

In plain terms:
- Actuator helps inspect health/metrics. Exact exposed endpoints depend on runtime config.

## Error Handling Conventions

- Input validation failures return `400` or `404`.
- Ingestion transient failures are logged and skipped so polling can continue.

## Planned API Expansion

Planned endpoints are tracked in [Roadmap](Roadmap), including:
- historical windows by corridor,
- corridor comparisons,
- incident-focused query APIs.
