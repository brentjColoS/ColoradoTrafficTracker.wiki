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

## 4) Verify readiness

```bash
curl "http://localhost:8081/routes/corridors"
curl "http://localhost:8080/api/traffic/health"
curl -H "X-API-Key: dev-local-key" "http://localhost:8080/api/traffic/latest?corridor=I25"
curl "http://localhost:8082/actuator/health"
```

Dashboard:

```text
http://localhost:8080/dashboard/
```

If `latest` returns `404`, wait one poll cycle and retry.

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
- `TRAFFIC_RETENTION_*`
- `TRAFFIC_OBS_*`
- `API_SECURITY_ENABLED`
- `API_SECURITY_KEYS`
- `API_RATE_LIMIT_ENABLED`
- `API_RATE_LIMIT_REQUESTS_PER_MINUTE`
- `SPRING_DATASOURCE_*`

See `.env.example` for defaults.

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
- Service connectivity issues: verify ports, datasource URL, and `ROUTES_BASE_URL`.

## IDE notes

- Open repository root as a Maven multi-module project.
- Use Java 21 SDK in IDE settings.
- Enable annotation processing if your IDE requires it.
