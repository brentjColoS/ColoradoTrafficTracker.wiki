# FAQ

This page answers the questions most people ask first when they land on this project.

## Why split this into three services?

To keep responsibilities clear:
- `routes-service` provides corridor definitions,
- `ingest-service` handles polling and persistence,
- `api-service` handles read/query access.

This separation makes debugging and future changes easier.

## Why store incidents as JSON text?

For MVP speed and flexibility while upstream incident payloads are still evolving. A normalized schema is planned as the project matures.

## Is this production-ready?

It is production-style and deployment-friendly, but still a portfolio MVP. Planned work includes migrations, richer tests, auth, and deeper observability.

## How often does ingest run?

Default interval is every 60 seconds (`traffic.pollSeconds`).

## What is the easiest local run path?

Use Docker Compose with `.env` configured, then hit:
- `GET /routes/corridors`
- `GET /api/traffic/health`
- `GET /api/traffic/latest?corridor=I25`

## Why does `latest` sometimes return `404` right after startup?

Usually this means ingest has not completed its first successful poll cycle yet. Wait one interval and try again.
