---
service: app
path: backend
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: high
sources:
- .pre-commit-config.yaml
- backend/Dockerfile
- backend/app/api/routes/items.py
- backend/app/api/routes/login.py
- backend/app/api/routes/private.py
- backend/app/api/routes/users.py
- backend/app/api/routes/utils.py
- backend/app/core/config.py
- backend/app/models.py
- backend/pyproject.toml
---

# app: working notes

Code in `backend` (Python; fastapi). Declared in backend/pyproject.toml:2. Every line below cites the file it comes from; the whole system is in [SYSTEM.md](../../SYSTEM.md).

## Conventions to follow

- Ruff: `backend/pyproject.toml`
- mypy: `backend/pyproject.toml`
- pre-commit hooks: `.pre-commit-config.yaml`
- Follow these files rather than general habits; nearer folders override farther ones.

## How to test

- Tests live in `backend/tests`.

## Build and run

- run: `["fastapi", "run", "--workers", "4"]` (backend/Dockerfile:65)
- build: `docker build -f backend/Dockerfile backend` (backend/Dockerfile:19)
- Runs as the container image `backend/Dockerfile` (backend/Dockerfile:19)

## Data it owns

- sqlalchemy (backend/app) (unknown, 2 tables; 2 personal-data fields, see [data/pii.md](../../data/pii.md)) (backend/app/models.py:87)
- Never log or copy personal-data values; schema changes go through migrations.

## Talks to

- Uses PostgreSQL (database; backend/pyproject.toml:15)
- Uses Sentry (observability; backend/pyproject.toml:18)
- Changing a call, event or contract here can break the units listed above; check them.

## Settings (names only)

Set in build, container, compose or deployment files: `PATH`, `PYTHONUNBUFFERED`, `UV_COMPILE_BYTECODE`, `UV_LINK_MODE`, `VITE_API_URL`

## Endpoints (23)

By area: users 10, items 5, login 2, utils 2, password-recovery 1, password-recovery-html-content 1, private 1, reset-password 1.
Every endpoint, with its source, is in [services/index.md](../../services/index.md).

## Business rules enforced here (read from the code)

- checked by _set_default_emails_from() (backend/app/core/config.py:51)
- checked by _enforce_non_default_secrets() (backend/app/core/config.py:79)
- title: 1 to 255 characters (backend/app/models.py:71)
- description: at most 255 characters (backend/app/models.py:72)
- title: 1 to 255 characters (backend/app/models.py:82)
- description: at most 255 characters (backend/app/models.py:83)
- new_password: 8 to 128 characters (backend/app/models.py:126)
- DATABASE_URL: checked by _use_psycopg_driver() (backend/app/core/config.py:33)
- More in [business/rules.md](../../business/rules.md)

## Domain terms defined here

- **Item** (backend/app/models.py:87)
- **User** (backend/app/models.py:51)
