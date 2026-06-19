# FAQ

This page answers common first-pass questions about the project.

## Why split this into three services?

To keep responsibilities clear:
- `routes-service` provides corridor definitions,
- `ingest-service` handles polling and persistence,
- `api-service` handles read/query access and dashboard hosting.

This separation reduces coupling and makes troubleshooting faster.

## Why is `incidentsJson` still present if incidents are normalized?

`incidentsJson` is kept for compatibility and quick raw-context review, while normalized incidents now live in `traffic_incident` for cleaner relational querying.

## Is this production-ready?

It is production-style and operationally disciplined, but still a portfolio project. Core platform capabilities are implemented, including a public single-host VPS deployment; future work focuses on deeper cloud variants, stronger automated coverage, alerting guidance, and expanded analytics.

## Can I view it online?

Yes. The public dashboard is hosted here:

[https://coloradotraffictracker.net/dashboard/](https://coloradotraffictracker.net/dashboard/)

The hosted version runs on a Hetzner VPS with Docker Compose and Caddy. GoDaddy DNS points the domain at the server, Caddy handles HTTPS, and the root domain redirects to `/dashboard/`.

## Why does the API require `X-API-Key`?

Protected `api-service` routes use API key auth to model baseline external-service posture and least-privilege access.

## Why is the dashboard public if APIs are protected?

In the default local Compose setup and current public deployment, the dashboard page and `/dashboard-api/**` are public because `DASHBOARD_PUBLIC_DATA_ENABLED=true`. That keeps browser testing and portfolio review simple. The protected `/api/**` surface still requires `X-API-Key`, and you can disable public dashboard data if you want the dashboard to sit behind your own proxy/auth arrangement.

## How often does ingest run?

Default interval is every 60 seconds (`traffic.pollSeconds`) in tile mode at zoom `11`, with a checked-in `45k/day` tile budget cap.

## Why are there speed-zone history endpoints if there is already corridor history?

Because corridor averages can look smooth even when one posted-speed section is changing. The zone history endpoints preserve those per-zone snapshots so the dashboard and analysis tools can tell the difference between calm traffic and hidden localized slowdowns.

## What does the mile-marker coverage endpoint show?

`GET /api/traffic/analytics/mile-marker-coverage` reports whether recent incident locations resolved to configured corridor mile markers, fell back to range interpolation, were direction-only, or landed off-corridor. It is a quick quality check after geometry or anchor changes.

## What is the easiest local run path?

Use Docker Compose with `.env` configured, then hit:
- `GET /routes/corridors`
- `GET /api/traffic/health`
- `GET /api/traffic/latest?corridor=I25` with `X-API-Key`
- `GET /dashboard/` in your browser

## Why does `latest` sometimes return `404` right after startup?

Usually ingest has not completed its first successful poll cycle yet. Wait one interval and retry.
