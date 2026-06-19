# Colorado Traffic Tracker

> A production-style backend project that transforms live traffic signals into clear, corridor-level and speed-zone insights.

[Architecture](Architecture) · [API Reference](API-Reference) · [Local Development](Local-Development) · [Testing Strategy](Testing-Strategy) · [Operations Runbook](Operations-Runbook) · [About Me](About-Me)

## Why This Project

Colorado traffic systems generate a lot of data, but turning that into reliable, usable outputs takes thoughtful engineering. This project shows how I approach backend work in practice: clear service boundaries, resilient integrations, practical observability, and maintainable documentation.

## Public Deployment

The project is now publicly hosted as a portfolio demo:

[https://coloradotraffictracker.net/dashboard/](https://coloradotraffictracker.net/dashboard/)

I deployed it without relying on my own computer by keeping the normal Docker Compose stack, moving it to a single Hetzner VPS, pointing the GoDaddy DNS record at that server, and putting Caddy in front for HTTPS. The public site exposes the dashboard and first-party dashboard read surface, while protected `/api/**` routes still model API-key access.

## What You'll Find

| Area | What it demonstrates |
|---|---|
| Multi-service design | Clear boundaries across route configuration, ingestion, and query APIs |
| Backend reliability | Retry logic, timeout handling, and defensive integration patterns |
| Data pipeline thinking | Polling, normalization, archive-inclusive history, speed-zone history, and persisted snapshots for analysis |
| Spatial and analyst usability | GeoJSON map responses plus corridor, direction, mile-marker references, and coverage checks for incidents |
| Delivery quality | Documentation, runbooks, CI workflow, local recovery helpers, and mode-aware stagnation assessment for maintainability |
| Public operations | Hetzner VPS hosting, GoDaddy DNS, Caddy HTTPS, boot startup, and daily update automation from `main` |

## Current local runtime standard

- `tile` mode is the default local/main path.
- The checked-in Compose defaults run at `z11`, `60s` polling, and a `45k/day` tile budget cap.
- The local dashboard uses `/dashboard-api/**`, which is public by default in Compose when `DASHBOARD_PUBLIC_DATA_ENABLED=true`.
- The public portfolio deployment is available at `https://coloradotraffictracker.net/dashboard/`.

## Builder Snapshot

<p align="center">
  <img src="images/profile.jpg" alt="Profile photo" width="220" />
</p>

I’m a Computer Science graduate from Colorado State University focused on backend/software engineering.

I’m using this project as a practical long-term build to strengthen the areas I care most about: microservice design, resilient API integrations, testing strategy, and operational quality. It has taken longer than I first expected because of everyday life commitments, but I keep returning to it because I genuinely enjoy the work and want the final result to be something I’m proud to ship.

## Explore The Project

- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Local Development](Local-Development)
- [Testing Strategy](Testing-Strategy)
- [Operations Runbook](Operations-Runbook)
- [Project Journey](Project-Journey)
- [Roadmap](Roadmap)
- [FAQ](FAQ)
- [About Me](About-Me)
