# Local Development

## Fast path (10-15 minutes)

1. Copy `.env.example` to `.env` and set `TOMTOM_API_KEY`.
2. Run Docker Compose.
3. Verify health endpoints and one protected API call.
4. Open dashboard in browser.

## Prerequisites

- Java 21
- Maven Wrapper (`mvnw` included)
- Docker + Docker Compose
- Optional: `curl`

## 1) Clone and configure

```bash
git clone <your-fork-or-repo-url>
cd ColoradoTrafficTracker
cp .env.example .env
```

PowerShell:

```powershell
Copy-Item .env.example .env
```

Set required values in `.env`:

```env
TOMTOM_API_KEY=your_real_key_here
API_SECURITY_KEYS=dev-local-key
```

In plain terms:
- Without a real TomTom key, ingest cannot collect real traffic data.
- Without the API key header, protected `api-service` routes return `401`.

## 2) Build all modules

```bash
./mvnw clean verify
```

Windows PowerShell:

```powershell
.\mvnw.cmd clean verify
```

## 3) Run with Docker Compose

```bash
docker compose up --build
```

This launches:
- `db` on `5432`
- `routes-service` on `8081`
- `ingest-service` on `8082`
- `api-service` on `8080`

By default, ingest now runs in `tile` mode at zoom `11` with quota guardrails tuned for about `43.2k` TomTom tile requests per day under a `45k/day` cap. Compose also loads the ingest key directly from `.env`, which helps avoid stale shell-exported `TOMTOM_API_KEY` values overriding the file you just configured. The local dashboard uses public `/dashboard-api/**` reads by default because `DASHBOARD_PUBLIC_DATA_ENABLED=true` in the checked-in local setup.

## 3a) Browser-safe local HTTPS mode

Some browsers auto-upgrade `localhost` traffic to HTTPS. When you want a browser-safe local setup, bootstrap the local certificate and start the optional proxy profile:

```bash
./scripts/setup-local-https.sh
docker compose --profile https up --build
```

Browser-safe local URLs:

```text
https://localhost/dashboard/
https://localhost/api/traffic/health
https://localhost/routes/corridors
https://localhost/ingest/actuator/health
```

## 4) Verify readiness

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
```

Dashboard:

```text
http://localhost:8080/dashboard/
```

No browser-entered API key is required in the default local Compose setup because the dashboard reads from `/dashboard-api/**`.

If `latest` returns `404`, wait one poll cycle and retry.
If `latest` returns a fresh sample with `null` speed fields, check `http://localhost:8082/actuator/health` before changing ingest settings. A `DEGRADED` `ingestionGap` status usually means the poller is running but the newest upstream response did not contain usable speed data.
`/api/traffic/anomalies` and `/api/traffic/forecast` can also return `200` with a `note` field until enough history exists to compute a baseline or forecast.

## 5) Run services individually (optional)

Start database only:

```bash
docker compose up db -d
```

Run services in separate terminals:

```bash
./mvnw -pl routes-service spring-boot:run
./mvnw -pl ingest-service spring-boot:run
./mvnw -pl api-service spring-boot:run
```

Ensure `SPRING_DATASOURCE_*` and `ROUTES_BASE_URL` point to reachable services.

## Environment variables (most important)

- `TOMTOM_API_KEY`
- `TRAFFIC_MODE` (`point` or `tile`)
- `TRAFFIC_TILE_ZOOM`
- `TRAFFIC_TILE_CONCURRENCY`
- `TRAFFIC_TILE_ROUTE_BUFFER_METERS`
- `TRAFFIC_TILE_QUOTA_TARGET_DAILY_REQUESTS`
- `TRAFFIC_TILE_QUOTA_ADAPTIVE_CAP_DAILY_REQUESTS`
- `TRAFFIC_TILE_QUOTA_HARD_STOP_DAILY_REQUESTS`
- `TRAFFIC_HTTP_CONNECT_TIMEOUT_SECONDS`
- `TRAFFIC_HTTP_RESPONSE_TIMEOUT_SECONDS`
- `TRAFFIC_MILE_MARKER_CALIBRATION_*`
- `TRAFFIC_RETENTION_*`
- `TRAFFIC_OBS_*`
- `TRAFFIC_TIMESERIES_*`
- `API_SECURITY_ENABLED`
- `API_SECURITY_KEYS`
- `API_RATE_LIMIT_ENABLED`
- `API_RATE_LIMIT_REQUESTS_PER_MINUTE`
- `API_RATE_LIMIT_TRUST_FORWARDED_FOR`
- `DASHBOARD_PUBLIC_DATA_ENABLED`
- `SPRING_DATASOURCE_*`

See `.env.example` for defaults.

## Long local runs

For repeated local health checks, start the watchdog after Compose is up:

```bash
./scripts/compose-health-watchdog.sh start .env
./scripts/compose-health-watchdog.sh status
./scripts/compose-health-watchdog.sh stop
```

After laptop sleep, Wi-Fi loss, or a Docker hiccup, the recovery drill gives you a bounded status/repair/snapshot workflow:

```bash
./scripts/local-recovery-drill.sh status .env
./scripts/local-recovery-drill.sh repair .env
./scripts/local-recovery-drill.sh snapshot .env
```

For overnight validation, copy the conservative template and use the soak runner:

```bash
cp overnight-test.env.example overnight-test.env
./scripts/overnight-test.sh start overnight-test.env
./scripts/overnight-test.sh report
./scripts/overnight-test.sh stop --down
```

## Testing

Run all tests:

```bash
./mvnw clean verify
```

Run one module:

```bash
./mvnw -pl ingest-service test
```

Run mutation tests:

```bash
./mvnw -Pmutation -pl routes-service,ingest-service,api-service -am test
```

PowerShell:

```powershell
.\mvnw.cmd clean verify
.\mvnw.cmd -Pmutation -pl routes-service,ingest-service,api-service -am test
```

## Troubleshooting quick notes

- `401 Unauthorized`: missing or incorrect `X-API-Key`.
- No data in API: check `TOMTOM_API_KEY` and ingest logs.
- `latest` returns `404`: ingest has not produced first sample yet.
- `latest` returns `null` speed fields: inspect ingest actuator health for a `DEGRADED` `ingestionGap` reason before changing tile/point settings.
- `timeseriesOptimization` is `DEGRADED`: Timescale-specific optimization steps were skipped; this is usually non-fatal in local dev unless you were explicitly testing Timescale features.
- Service connectivity issues: verify ports, datasource URL, and `ROUTES_BASE_URL`.

## IDE notes

- Open repository root as a Maven multi-module project.
- Use Java 21 SDK in IDE settings.
- Enable annotation processing if your IDE requires it.
