---
layer: integration
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: high
sources:
- .env
- backend/pyproject.toml
- compose.override.yml
- compose.yml
- frontend/playwright.config.ts
---

# Interfaces

0 call paths between the repository's own units, 3 outside systems used, and 0 event or topic names. Every row cites the file and line that shows it. Setting values are never copied.

## Calls between units

No call from one unit to another was found.

## Outside systems

| Unit | System | Kind | Found from | Source |
|---|---|---|---|---|
| fastapi-full-stack-template | PostgreSQL | database | setting POSTGRES_PASSWORD; image postgres:18 | .env:17 (+3) |
| fastapi-full-stack-template | SMTP email server | email | setting SMTP_HOST; setting SMTP_TLS | .env:11 (+4) |
| fastapi-full-stack-template | Sentry | observability | setting SENTRY_DSN | compose.yml:65 |
| app | PostgreSQL | database | dependency psycopg | backend/pyproject.toml:15 |
| app | Sentry | observability | dependency sentry-sdk | backend/pyproject.toml:18 |

## Events and topics

No event subscription or topic publish was found.

## Addresses of things outside the repository

Settings that hold an address the code connects to, but that name none of this repository's units. Names only.

| Unit | Setting | Source |
|---|---|---|
| frontend | `PLAYWRIGHT_BASE_URL` | frontend/playwright.config.ts:4 (+1) |

## Not determined

Nothing was left undetermined.

Not read yet: HTTP calls whose path is built at run time (only a path written in the code, matched to a route another unit serves, a literal address or an address setting is read), message consumers outside .NET event buses, webhooks.
