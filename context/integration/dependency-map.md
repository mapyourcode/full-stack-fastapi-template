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

# Dependency map

Solid arrows: one unit calls another (label: protocol, when known). Dotted arrows: a unit uses an outside system. Sources for every arrow are in [interfaces.md](interfaces.md).

```mermaid
flowchart LR
  u___fastapi_full_stack_template["fastapi-full-stack-template"]
  u_backend_app["app"]
  s_PostgreSQL[("PostgreSQL")]
  s_SMTP_email_server[("SMTP email server")]
  s_Sentry[("Sentry")]
  u___fastapi_full_stack_template -.-> s_PostgreSQL
  u___fastapi_full_stack_template -.-> s_SMTP_email_server
  u___fastapi_full_stack_template -.-> s_Sentry
  u_backend_app -.-> s_PostgreSQL
  u_backend_app -.-> s_Sentry
```
