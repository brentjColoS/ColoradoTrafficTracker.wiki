# Project Journey

This page captures notable milestones and why each one mattered.

## 2026-06-19 - Public hosted portfolio deployment

- Pointed `coloradotraffictracker.net` at the Hetzner server through GoDaddy DNS.
- Put Caddy in front of the Compose stack for HTTPS and a root-domain redirect to `/dashboard/`.
- Kept app and database ports bound behind the proxy while exposing the dashboard publicly.
- Added operational commands for manual server reset/rebuild and daily auto-update from `main`.
- Verified the live dashboard, stylesheet, and JavaScript assets over HTTPS.

### Why this mattered

This turned the project from a local/demo-ready portfolio repository into something a reviewer can actually open in a browser. It also forced the deployment story to become real: DNS, TLS, boot startup, update workflow, public/private API boundaries, and server recovery all had to be understandable enough for me to operate them.

## 2026-06-18 - Operations and location-quality hardening

- Added browser-safe local HTTPS support, Compose health watchdog, local recovery drill, and overnight soak workflow.
- Added a single-host VPS deployment guide with Caddy and systemd examples.
- Added corridor mile-marker anchors, incident resolution metadata, startup calibration, and a coverage assessment API.
- Added speed-zone history and dashboard summary refinements that prefer usable samples when appropriate.

### Why this mattered

This moved the project from a strong local demo toward something easier to run for long sessions, recover after common local failures, and inspect for location-data quality.

## 2026-04-05 - Testing hardening and quality gates

- Added expanded unit and regression tests across `api-service`, `ingest-service`, and `routes-service`.
- Added JaCoCo coverage checks into Maven `verify`.
- Added PIT mutation testing profile and CI mutation job with report artifacts.
- Added dedicated wiki documentation for testing strategy and command workflows.

### Why this mattered

This moved testing from "best effort" to enforced quality gates with measurable confidence signals.

## 2026-04-03 - Repository quality and documentation overhaul

- Reworked README into a full project narrative.
- Built technical wiki pages for architecture, API, local development, and operations.
- Added roadmap/changelog and contributor-facing templates.
- Added CI workflow support for repeatable verification.

### Why this mattered

Implementation quality is hard to evaluate without strong documentation. This milestone made the project easier for hiring managers and engineers to evaluate quickly.

## 2026-04-03 - Platform hardening milestones

- Added historical and corridor-list read APIs.
- Added data governance foundation (migrations, retention, incident normalization).
- Added observability baseline (metrics, correlation context, health indicators).
- Added productization baseline (API key auth, throttling, caching, cloud profile).

### Why this mattered

This moved the project from "works locally" to "operationally explainable and externally consumable."

## 2026-04-03 - Stretch goals delivered

- Added anomaly detection endpoint.
- Added congestion forecasting endpoint.
- Added browser dashboard for live and historical traffic visibility.

### Why this mattered

These additions made the project easier to demo and helped connect backend infrastructure work to user-facing outcomes.

## Earlier implementation highlights

### Multi-service decomposition

- Split responsibilities across `routes-service`, `ingest-service`, and `api-service`.
- Kept module boundaries explicit in the Maven parent project.

### Polling and persistence foundation

- Implemented scheduled polling in ingest service.
- Added corridor-level aggregation and persistence in relational storage.

### External API integration hardening

- Added retry/backoff and timeout behavior for upstream calls.
- Added tile-based ingest mode with quota-aware controls.

## Next focus

See [Roadmap](Roadmap) for upcoming backlog priorities.
