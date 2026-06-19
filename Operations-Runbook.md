# Operations Runbook

## Operational objective

Keep ingestion healthy, API latency predictable, and external quota usage controlled.

In plain terms:
- keep data flowing,
- avoid repeated upstream failures,
- recover quickly when polling drifts.

## Service inventory

- `routes-service` (`:8081`): corridor metadata provider
- `ingest-service` (`:8082`): scheduled polling + persistence
- `api-service` (`:8080`): query API + dashboard host
- `db` (`:5432`): Postgres/Timescale storage

## Public hosted deployment

Current public dashboard:

```text
https://coloradotraffictracker.net/dashboard/
```

How it is hosted:

- Hetzner VPS running Ubuntu, Docker Compose, and the normal project services.
- GoDaddy DNS `A` record points `coloradotraffictracker.net` at the server IPv4.
- Caddy terminates HTTPS and redirects the root domain to `/dashboard/`.
- Compose binds app/database ports behind the proxy instead of exposing them directly.
- A `systemd` boot service keeps the stack running after restart.
- A daily `systemd` timer can pull `origin/main` and rebuild the containers so the server follows the portfolio branch.

Public checks:

```bash
curl -I https://coloradotraffictracker.net/dashboard/
curl -I https://coloradotraffictracker.net/dashboard/dashboard.css
curl -I https://coloradotraffictracker.net/dashboard/dashboard.js
```

Server-side deploy/reset to current `main`:

```bash
cd /opt/colorado-traffic-tracker
git fetch origin main
git checkout main
git reset --hard origin/main
APP_ENV_FILE=.env.cloud docker compose --env-file .env.cloud down
APP_ENV_FILE=.env.cloud docker compose --env-file .env.cloud up -d --build --remove-orphans
```

Timer checks:

```bash
systemctl status colorado-traffic-tracker-auto-update.timer --no-pager
journalctl -u colorado-traffic-tracker-auto-update.service -n 100 --no-pager
```

## Standard startup

```bash
docker compose up --build -d
```

Optional browser-safe HTTPS startup:

```bash
./scripts/setup-local-https.sh
docker compose --profile https up --build -d
```

Check status:

```bash
docker compose ps
```

## Core health checks

```bash
curl "http://localhost:8081/routes/corridors"
curl "http://localhost:8080/api/traffic/health"
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/latest?corridor=I25"
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/zones/history?corridor=I25&windowMinutes=120&limit=240"
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/summary?corridor=I25&preferUsable=true"
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/map/corridors"
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/analytics/corridors?windowHours=168"
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/analytics/mile-marker-coverage?windowHours=168"
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/system/provider-status"
curl "http://localhost:8080/dashboard-api/system/provider-status"
curl "http://localhost:8082/actuator/health"
curl "http://localhost:8082/actuator/metrics"
```

Dashboard check:

```text
http://localhost:8080/dashboard/
```

Browser-safe local HTTPS dashboard:

```text
https://localhost/dashboard/
```

Quick interpretation:
- `routes/corridors` returns route list,
- `api/traffic/health` returns `ok`,
- `latest` returns data after ingest polls,
- `zones/history` shows whether posted-speed sections are moving even when the corridor average is smooth,
- `summary` returns the dashboard read model for one corridor,
- `analytics/mile-marker-coverage` shows whether incident mile markers are resolving through anchors, range interpolation, or fallback methods,
- `dashboard-api/system/provider-status` exposes the latest provider guard state,
- ingest actuator health includes ingestion gap, quota pressure, and timeseries optimization indicators.

## Log inspection

```bash
docker compose logs ingest-service --tail=200
docker compose logs api-service --tail=200
docker compose logs routes-service --tail=200
```

Watch for:
- missing/invalid `TOMTOM_API_KEY`
- repeated timeout/retry loops
- zero-corridor responses from `routes-service`
- DB connection failures
- repeated `401` or `429` responses on `api-service`

## Ingestion modes

### Point mode

```env
TRAFFIC_MODE=point
```

Use for lower upstream request cost.

### Tile mode

```env
TRAFFIC_MODE=tile
TRAFFIC_TILE_ZOOM=11
TRAFFIC_TILE_CONCURRENCY=4
TRAFFIC_TILE_ROUTE_BUFFER_METERS=500
TRAFFIC_TILE_QUOTA_TARGET_DAILY_REQUESTS=45000
TRAFFIC_TILE_QUOTA_ADAPTIVE_CAP_DAILY_REQUESTS=45000
TRAFFIC_TILE_QUOTA_HARD_STOP_DAILY_REQUESTS=45000
```

This is the default local mode on `main`. It targets roughly `43.2k` tile requests per day while keeping route-following coverage close to one sample point every half mile.

## Common incidents and response

### Incident: no rows in `traffic_sample`

Checks:
- confirm `TOMTOM_API_KEY` is valid,
- confirm `routes-service` is reachable,
- inspect ingest logs for upstream failures.

### Incident: `latest` returns `404`

Checks:
- verify corridor name (for example `I25`, `I70`),
- verify ingest has completed at least one successful poll cycle.

### Incident: `latest` returns fresh rows with `null` speed fields

Checks:
- inspect `http://localhost:8082/actuator/health`,
- look for `ingestionGap=DEGRADED` with `Latest sample contains no usable speed data`,
- confirm the issue is upstream/live-data quality before tuning tile parameters.

### Incident: `timeseriesOptimization=DEGRADED`

Checks:
- inspect ingest logs for skipped hypertable, compression, or continuous aggregate statements,
- confirm the service still started and normal polling continues,
- treat this as a capabilities/optimization gap unless a feature specifically depends on Timescale behavior.

### Incident: `401 Unauthorized` on query API

Checks:
- confirm `X-API-Key` header is present,
- confirm key exists in `API_SECURITY_KEYS`.

### Incident: frequent `429 Too Many Requests`

Actions:
- reduce client poll frequency,
- increase `API_RATE_LIMIT_REQUESTS_PER_MINUTE` if operationally justified,
- keep dashboard/manual checks from auto-refresh loops.

### Incident: upstream quota pressure

Actions:
- lower tile zoom,
- increase `traffic.pollSeconds`,
- reduce tile concurrency,
- switch to point mode only when that upstream endpoint has healthy quota and you explicitly want that path.

## Data operations

Inspect recent samples:

```bash
docker exec -it traffic-db psql -U traffic -d traffic -c "select corridor, polled_at, avg_current_speed from traffic_sample order by polled_at desc limit 20;"
```

Inspect normalized incidents:

```bash
docker exec -it traffic-db psql -U traffic -d traffic -c "select corridor, polled_at, road_number, delay_seconds from traffic_incident order by polled_at desc limit 20;"
```

Inspect archive-inclusive sample history:

```bash
docker exec -it traffic-db psql -U traffic -d traffic -c "select corridor, polled_at, is_archived, avg_current_speed from traffic_sample_all order by polled_at desc limit 20;"
```

Inspect hotspot rollups:

```bash
docker exec -it traffic-db psql -U traffic -d traffic -c "select corridor, travel_direction, mile_marker_band, incident_count from traffic_incident_hotspot order by incident_count desc limit 20;"
```

Inspect mile-marker resolution quality:

```bash
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/analytics/mile-marker-coverage?windowHours=168"
docker exec -it traffic-db psql -U traffic -d traffic -c "select corridor, mile_marker_method, count(*) from traffic_incident_all group by corridor, mile_marker_method order by corridor, count(*) desc;"
```

## Local resilience helpers

Watchdog:

```bash
./scripts/compose-health-watchdog.sh start .env
./scripts/compose-health-watchdog.sh status
./scripts/compose-health-watchdog.sh stop
```

Recovery drill:

```bash
./scripts/local-recovery-drill.sh status .env
./scripts/local-recovery-drill.sh repair .env
./scripts/local-recovery-drill.sh snapshot .env
```

Overnight soak:

```bash
cp overnight-test.env.example overnight-test.env
./scripts/overnight-test.sh start overnight-test.env
./scripts/overnight-test.sh report
./scripts/overnight-test.sh stop --down
```

## Backup and restore (local/dev)

Backup:

```bash
docker exec -t traffic-db pg_dump -U traffic traffic > backup.sql
```

Restore:

```bash
cat backup.sql | docker exec -i traffic-db psql -U traffic -d traffic
```

## Deployment checklist

Before promoting a release:

- CI is green
- `docker compose up --build` succeeds
- health checks and protected API checks pass
- public dashboard checks pass at `https://coloradotraffictracker.net/dashboard/`
- wiki staging pages in `.wiki_tmp/` and tracked README docs are aligned
- secrets are not committed
- README/wiki/changelog are updated

## Triage order (when unsure)

1. Check container health (`docker compose ps`).
2. Check `routes-service` and `api-service` health endpoints.
3. Check ingest actuator health + logs.
4. Check DB connectivity.
5. Re-test `latest` after one poll interval.
