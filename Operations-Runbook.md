# Operations Runbook

## Operational Objective

Keep ingestion healthy, maintain API responsiveness, and avoid external quota exhaustion.

In plain terms:
- Keep data flowing, avoid noisy failures, and avoid burning external API limits.

## Service Inventory

- `routes-service` (`:8081`): corridor metadata provider.
- `ingest-service` (`:8082`): scheduled polling and persistence.
- `api-service` (`:8080`): read/query API.
- `db` (`:5432`): persistent storage.

## Standard Startup

```bash
docker compose up --build -d
```

Check status:

```bash
docker compose ps
```

## Health Checks

```bash
curl "http://localhost:8081/routes/corridors"
curl "http://localhost:8080/api/traffic/health"
curl "http://localhost:8080/api/traffic/latest?corridor=I25"
```

Quick interpretation:
- corridors endpoint should return route list,
- health should return `ok`,
- latest should return a sample once ingest has completed polling.

## Log Inspection

```bash
docker compose logs ingest-service --tail=200
docker compose logs api-service --tail=200
docker compose logs routes-service --tail=200
```

Watch for:
- missing `TOMTOM_API_KEY`
- repeated timeout/retry loops
- zero-corridor responses
- database connectivity errors

## Ingestion Modes

### Point mode

```env
TRAFFIC_MODE=point
```

Use when you want simpler, lower-cost polling.

### Tile mode

```env
TRAFFIC_MODE=tile
TRAFFIC_TILE_ZOOM=10
TRAFFIC_TILE_CONCURRENCY=4
TRAFFIC_TILE_ROUTE_BUFFER_METERS=500
```

Use when you want richer coverage and can manage request budget more carefully.

## Common Incidents and Response

### Incident: No rows in `traffic_sample`

Checks:
- confirm `TOMTOM_API_KEY` is valid,
- confirm `routes-service` is reachable,
- inspect ingest logs for upstream failures.

### Incident: `latest` returns `404`

Checks:
- corridor name matches configured keys (`I25`, `I70`, ...),
- ingest has completed at least one successful cycle.

### Incident: High upstream request volume

Actions:
- lower tile zoom,
- increase `traffic.pollSeconds`,
- switch temporarily to point mode.

## Data Operations

Inspect recent samples:

```bash
docker exec -it traffic-db psql -U traffic -d traffic -c "select corridor, polled_at, avg_current_speed from traffic_sample order by polled_at desc limit 20;"
```

## Backup and Restore (Local/Dev)

Backup:

```bash
docker exec -t traffic-db pg_dump -U traffic traffic > backup.sql
```

Restore:

```bash
cat backup.sql | docker exec -i traffic-db psql -U traffic -d traffic
```

## Deployment Checklist

Before promoting any release:

- verify CI is green,
- verify `docker compose up --build` works,
- verify `latest` endpoint returns data,
- verify no secrets are committed,
- update changelog/wiki notes.

## Triage Order (When Unsure)

1. Check container health (`docker compose ps`).
2. Check `routes-service` and `api-service` endpoints.
3. Check ingest logs for upstream/API key issues.
4. Check database connectivity.
5. Re-test `latest` after one poll interval.
