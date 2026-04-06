# Roadmap

This roadmap tracks what is done and what is next as the project moves from a strong portfolio build to deeper production readiness.

## Current stage (April 2026)

- Core platform and stretch goals are complete:
  - ingest pipeline with point/tile modes,
  - read APIs (`latest`, `history`, `corridors`),
  - data governance foundation (Flyway, retention, incident normalization),
  - observability and health indicators,
  - API security, throttling, and caching,
  - anomaly detection, forecasting, and a browser dashboard.
  - expanded testing baseline: unit/regression coverage gates plus mutation testing in CI.

## Completed milestones

### Milestone 1: API maturity

- Added historical endpoint (`/api/traffic/history`).
- Added corridor list endpoint (`/api/traffic/corridors`).
- Added DTO-based API contracts.

### Milestone 2: Data governance

- Added Flyway migrations in services.
- Added retention/archival cleanup strategy.
- Normalized incidents into dedicated relational rows.

### Milestone 3: Observability

- Added poll-cycle and per-corridor metrics.
- Added correlation-aware logging context.
- Added health indicators for ingestion gap and tile quota pressure.

### Milestone 4: Productization

- Added API key auth and role-based endpoint security.
- Added per-minute throttling.
- Added response caching and cloud profile.

### Stretch goals

- Added corridor anomaly detection endpoint.
- Added congestion forecasting endpoint.
- Added browser dashboard for live/historical view.

## Next-up backlog

- Add deployment manifests for cloud runtime targets (for example container app or Kubernetes variants).
- Add richer test coverage for dashboard and end-to-end API flows.
- Add SLO-style operational targets and alert wiring guidance.
- Add stronger historical analytics (corridor comparison and time-of-day trends).
