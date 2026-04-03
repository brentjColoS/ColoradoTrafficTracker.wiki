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

It is production-style and operationally disciplined, but still a portfolio project. Core platform capabilities are implemented; future work focuses on deeper cloud deployment patterns, stronger automated coverage, and expanded analytics.

## Why does the API require `X-API-Key`?

Protected `api-service` routes use API key auth to model baseline external-service posture and least-privilege access.

## Why is the dashboard public if APIs are protected?

The dashboard page itself is static and public for convenience, but data calls from the dashboard still require a valid API key entered in-page.

## How often does ingest run?

Default interval is every 60 seconds (`traffic.pollSeconds`).

## What is the easiest local run path?

Use Docker Compose with `.env` configured, then hit:
- `GET /routes/corridors`
- `GET /api/traffic/health`
- `GET /api/traffic/latest?corridor=I25` with `X-API-Key`
- `GET /dashboard/` in your browser

## Why does `latest` sometimes return `404` right after startup?

Usually ingest has not completed its first successful poll cycle yet. Wait one interval and retry.
