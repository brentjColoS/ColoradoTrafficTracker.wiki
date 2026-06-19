# Roadmap

This roadmap tracks what is done and what is next as the project moves from a strong portfolio build to deeper production readiness.

## Current stage (June 2026)

- Core platform and stretch goals are complete:
  - ingest pipeline with point/tile modes,
  - read APIs (`latest`, `history`, `corridors`),
  - data governance foundation (Flyway, retention, incident normalization, archive-inclusive history),
  - map-ready corridor and incident surfaces,
  - analytics views and endpoints for corridor rollups, trends, and hotspots,
  - observability and health indicators,
  - API security, throttling, and caching,
  - anomaly detection, forecasting, and a browser dashboard,
  - speed-zone history and stagnation-aware dashboard summaries,
  - mile-marker anchors, calibration, and coverage assessment,
  - browser-safe local HTTPS, health watchdog, recovery drill, overnight soak runner, single-host VPS deployment guide, and public Hetzner/Caddy hosting at `coloradotraffictracker.net`,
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
- Added shared views that unify live and archived history.

### Milestone 3: Spatial and analyst usability

- Added corridor reference metadata and geometry fields.
- Added incident direction, nearest mile marker, location labels, resolution methods, confidence, and distance-to-corridor fields.
- Added GeoJSON-style map endpoints for corridors and incidents.
- Added mile-marker anchor configuration, startup calibration, and coverage assessment endpoint.

### Milestone 4: Observability

- Added poll-cycle and per-corridor metrics.
- Added correlation-aware logging context.
- Added health indicators for ingestion gap, tile quota pressure, and Timescale optimization status.

### Milestone 5: Productization

- Added API key auth and role-based endpoint security.
- Added per-minute throttling.
- Added response caching and cloud profile.

### Milestone 6: Analytics and dashboard

- Added corridor summary, trend, and hotspot analytics endpoints.
- Added browser dashboard for live/historical view.
- Added mode-aware stagnation assessment and provider-status surface for dashboard operations.
- Added speed-zone history persistence and query endpoints.

### Milestone 7: Local and VPS operations

- Added browser-safe local HTTPS profile and setup script.
- Added Compose health watchdog and local recovery drill scripts.
- Added overnight soak runner and conservative overnight env template.
- Added single-host VPS deployment guide with Caddy and systemd examples.
- Brought up the public portfolio dashboard at `https://coloradotraffictracker.net/dashboard/`.
- Added manual server reset/rebuild and daily auto-update workflow from `main`.

### Stretch goals

- Added corridor anomaly detection endpoint.
- Added congestion forecasting endpoint.

## Next-up backlog

- Add deployment manifests for cloud runtime targets (for example container app or Kubernetes variants).
- Deepen roadway-aligned corridor geometry and mile-marker anchor coverage.
- Add richer test coverage for dashboard and end-to-end API flows.
- Add SLO-style operational targets, uptime checks, and alert wiring guidance for the public deployment.
- Add deeper comparative analytics and visualization layers on top of the current rollups.
- Fine-tune semantic speed-state diagnostics before promoting them to a stronger first-class signal.
