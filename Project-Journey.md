# Project Journey

This page captures notable milestones and why each one mattered.

## 2026-04-03

### Documentation and project presentation overhaul

- Reworked README into a complete project narrative.
- Built technical wiki pages for architecture, API, local dev, and operations.
- Added roadmap/changelog and contributor-facing templates.
- Added CI workflow support for repeatable verification.

### Why this mattered

The implementation already worked, but onboarding and storytelling were thin. This milestone made the project easier for hiring managers and engineers to evaluate quickly.

## Earlier implementation highlights

### Multi-service decomposition

- Split responsibilities across `routes-service`, `ingest-service`, and `api-service`.
- Kept module boundaries explicit through the Maven parent project.

### Polling and persistence foundation

- Implemented scheduled polling in ingest service.
- Added corridor-level aggregation and persistence in relational storage.

### External API integration hardening

- Added retry/backoff and timeout behavior for upstream calls.
- Added tile-based ingest mode with quota-aware adaptive controls.

### Read API baseline

- Exposed latest-corridor snapshot endpoint for client use.

## Next focus

See [Roadmap](Roadmap) for near-term milestones and stretch goals.
