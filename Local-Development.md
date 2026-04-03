# Local Development

## Fast Path (10-15 Minutes)

If you just want to see the system running quickly:

1. Copy env template and add your API key.
2. Run Docker Compose.
3. Hit health and sample endpoints.

That is enough to validate the full pipeline.

## Prerequisites

- Java 21
- Maven Wrapper (`mvnw` included)
- Docker + Docker Compose
- Optional: `curl`

## 1. Clone and configure

```bash
git clone <your-fork-or-repo-url>
cd ColoradoTrafficTracker
cp .env.example .env
```

PowerShell alternative:

```powershell
Copy-Item .env.example .env
```

Set a valid key in `.env`:

```env
TOMTOM_API_KEY=your_real_key_here
```

In plain terms:
- Without a valid key, ingest will start but skip real polling.

## 2. Build all modules

```bash
./mvnw clean verify
```

Windows PowerShell:

```powershell
.\mvnw.cmd clean verify
```

## 3. Run with Docker Compose

```bash
docker compose up --build
```

This launches:
- `db` (Timescale/Postgres)
- `routes-service` on `8081`
- `ingest-service` on `8082`
- `api-service` on `8080`

In plain terms:
- Compose is the easiest way to start the full stack together.

## 4. Verify service readiness

```bash
curl "http://localhost:8081/routes/corridors"
curl "http://localhost:8080/api/traffic/health"
```

After at least one poll interval:

```bash
curl "http://localhost:8080/api/traffic/latest?corridor=I25"
```

If you get `404` on `latest`, wait one more poll cycle and retry.

## 5. Run services individually (without Compose)

### Start database container only

```bash
docker compose up db -d
```

### Run services in separate terminals

```bash
./mvnw -pl routes-service spring-boot:run
./mvnw -pl ingest-service spring-boot:run
./mvnw -pl api-service spring-boot:run
```

Ensure datasource and `ROUTES_BASE_URL` point to reachable services.

## Environment Variables (Most Important)

- `TOMTOM_API_KEY`: required for ingest data collection.
- `TRAFFIC_MODE`: `point` or `tile`.
- `TRAFFIC_TILE_ZOOM`: tile detail level (higher can mean more requests).
- `TRAFFIC_TILE_CONCURRENCY`: parallel tile calls.
- `TRAFFIC_TILE_ROUTE_BUFFER_METERS`: route proximity filter.
- `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`.

See `.env.example` for defaults.

## Testing

Run all tests:

```bash
./mvnw test
```

Run one module:

```bash
./mvnw -pl ingest-service test
```

## Troubleshooting Quick Notes

- No data in API: check `TOMTOM_API_KEY` and ingest logs.
- `latest` returns `404`: corridor likely has no rows yet.
- Services fail to connect: confirm ports and datasource URL values.

## IDE Notes

- Open repo root as a Maven multi-module project.
- Use Java 21 SDK in IDE settings.
- Enable annotation processing if your IDE needs it.
