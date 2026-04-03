# Roadmap

This roadmap outlines how the project moves from solid MVP to production-strength platform.

## Current stage

- MVP complete for corridor ingest + latest snapshot read API.

## Milestone 1: API maturity

**Target outcomes**
- Add historical endpoint (`/api/traffic/history?corridor=...&window=...`)
- Add corridor list endpoint in `api-service`
- Introduce response DTOs to decouple persistence entities from API contracts

**Success criteria**
- Clients can retrieve latest + recent trend slices without DB access.

## Milestone 2: Data governance

**Target outcomes**
- Introduce migration tooling (Flyway/Liquibase)
- Define retention and archival strategy
- Normalize incidents into dedicated relational tables

**Success criteria**
- Schema evolution is versioned and reproducible.

## Milestone 3: Observability

**Target outcomes**
- Structured logging with correlation IDs
- Metrics for poll success/failure, latency, and ingest volume
- Alerts for ingestion gaps and quota pressure

**Success criteria**
- Operational health is diagnosable without deep code-level debugging.

## Milestone 4: Productization

**Target outcomes**
- Authn/authz for API endpoints
- Usage throttling and caching
- Cloud deployment profile

**Success criteria**
- Externally consumable service posture with baseline security controls.

## Stretch goals

- Corridor anomaly detection
- Congestion forecasting integration
- Frontend dashboard for live and historical visualization
