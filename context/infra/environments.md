---
layer: infra
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: high
sources:
- .github/workflows/bump-pre-commit-hooks.yml
- .github/workflows/coverage-status.yml
- .github/workflows/create-draft-release.yml
- .github/workflows/deploy-docker-compose.yml
- .github/workflows/deploy.yml
- .github/workflows/detect-conflicts.yml
- .github/workflows/guard-dependencies.yml
- .github/workflows/issue-manager.yml
- .github/workflows/playwright.yml
- .github/workflows/pre-commit.yml
- .github/workflows/prepare-release.yml
- .github/workflows/test-backend.yml
- .github/workflows/test-docker-compose.yml
- .github/workflows/zizmor.yml
- backend/Dockerfile
- compose.deploy.yml
- compose.override.yml
- compose.yml
- frontend/Dockerfile.playwright
---

# Environments and deployment

Read from build, deploy and CI files: 14 CI/CD pipelines, 10 compose services, 2 container images. Every row cites its file and line; values of settings and secrets are never copied, only their names.

## Named environments

| Environment | Named by | Source |
|---|---|---|
| `deploy` | compose file | compose.deploy.yml:1 |

## Container images (2)

| Name | Details | Source |
|---|---|---|
| `backend/Dockerfile` | final stage from `python:3.14`, 2 stages | backend/Dockerfile:19 |
| `frontend/Dockerfile.playwright` | final stage from `mcr.microsoft.com/playwright:v1.65.1-noble`, 1 stage | frontend/Dockerfile.playwright:1 |

## Compose services (10)

| Name | Details | Source |
|---|---|---|
| `compose.deploy.yml#adminer` | - | compose.deploy.yml:37 |
| `compose.deploy.yml#backend` | - | compose.deploy.yml:47 |
| `compose.deploy.yml#db` | - | compose.deploy.yml:34 |
| `compose.deploy.yml#proxy` | -; ports 80:80, 443:443 | compose.deploy.yml:3 |
| `compose.override.yml#mailpit` | image `axllent/mailpit`; ports 8025:8025, 1025:1025 | compose.override.yml:71 |
| `compose.override.yml#playwright` | built from `.`; ports 9323:9323; after backend, mailpit | compose.override.yml:77 |
| `compose.yml#adminer` | image `adminer`; after db | compose.yml:34 |
| `compose.yml#backend` | image `backend:latest`; after db | compose.yml:49 |
| `compose.yml#db` | image `postgres:18` | compose.yml:20 |
| `compose.yml#proxy` | image `traefik:v3.7` | compose.yml:3 |

## CI/CD pipelines (14)

| Name | Details | Source |
|---|---|---|
| `.github/workflows/bump-pre-commit-hooks.yml` | github-actions: "Bump pre-commit hooks"; on schedule, workflow_dispatch; jobs bump-pre-commit-hooks | .github/workflows/bump-pre-commit-hooks.yml:1 |
| `.github/workflows/coverage-status.yml` | github-actions: "Coverage status"; on workflow_run; jobs report | .github/workflows/coverage-status.yml:1 |
| `.github/workflows/create-draft-release.yml` | github-actions: "Create Draft Release"; on pull_request; jobs create-draft-release | .github/workflows/create-draft-release.yml:1 |
| `.github/workflows/deploy-docker-compose.yml` | github-actions: "Deploy with Docker Compose"; on workflow_dispatch; jobs deploy | .github/workflows/deploy-docker-compose.yml:1 |
| `.github/workflows/deploy.yml` | github-actions: "Deploy"; on push, workflow_dispatch; jobs deploy | .github/workflows/deploy.yml:1 |
| `.github/workflows/detect-conflicts.yml` | github-actions: "Conflict detector"; on push, schedule; jobs main | .github/workflows/detect-conflicts.yml:1 |
| `.github/workflows/guard-dependencies.yml` | github-actions: "Guard Dependencies"; on schedule; jobs check-author | .github/workflows/guard-dependencies.yml:1 |
| `.github/workflows/issue-manager.yml` | github-actions: "Issue Manager"; on schedule, issues, workflow_dispatch; jobs issue-manager | .github/workflows/issue-manager.yml:1 |
| `.github/workflows/playwright.yml` | github-actions: "Playwright Tests"; on push, pull_request, workflow_dispatch; jobs changes, test-playwright, merge-playwright-reports, alls-green-playwright | .github/workflows/playwright.yml:1 |
| `.github/workflows/pre-commit.yml` | github-actions: "pre-commit"; on pull_request; jobs pre-commit, pre-commit-alls-green | .github/workflows/pre-commit.yml:1 |
| `.github/workflows/prepare-release.yml` | github-actions: "Prepare Release"; on workflow_dispatch; jobs prepare-release | .github/workflows/prepare-release.yml:1 |
| `.github/workflows/test-backend.yml` | github-actions: "Test Backend"; on push, pull_request; jobs test-backend | .github/workflows/test-backend.yml:1 |
| `.github/workflows/test-docker-compose.yml` | github-actions: "Test Docker Compose"; on push, pull_request; jobs test-docker-compose | .github/workflows/test-docker-compose.yml:1 |
| `.github/workflows/zizmor.yml` | github-actions: "Zizmor"; on push, pull_request, workflow_dispatch; jobs zizmor | .github/workflows/zizmor.yml:1 |

## Settings read from the environment (36)

Names only. Where they are set is listed so you know where to change them.

| Name | Set or read in | Source |
|---|---|---|
| `ADMINER_DESIGN` | compose.yml service adminer | compose.yml:39 |
| `ARTIFACT_ID` | .github/workflows/test-backend.yml (CI env) | .github/workflows/test-backend.yml:65 |
| `BASE_BRANCH` | .github/workflows/bump-pre-commit-hooks.yml (CI env); .github/workflows/prepare-release.yml (CI env) | .github/workflows/bump-pre-commit-hooks.yml:45 (+1) |
| `BUMP` | .github/workflows/prepare-release.yml (CI env) | .github/workflows/prepare-release.yml:46 |
| `CAN_PUSH` | .github/workflows/pre-commit.yml (CI env) | .github/workflows/pre-commit.yml:8 |
| `CI` | compose.override.yml service playwright; frontend/playwright.config.ts (read in code) | compose.override.yml:95 (+4) |
| `DATABASE_URL` | .github/workflows/deploy.yml (CI env); compose.yml service backend | .github/workflows/deploy.yml:45 (+1) |
| `DOMAIN` | .github/workflows/deploy-docker-compose.yml (CI env) | .github/workflows/deploy-docker-compose.yml:20 |
| `EMAILS_FROM_EMAIL` | .github/workflows/deploy-docker-compose.yml (CI env); compose.yml service backend | .github/workflows/deploy-docker-compose.yml:28 (+1) |
| `FASTAPI_CLOUD_APP_ID` | .github/workflows/deploy.yml (CI env) | .github/workflows/deploy.yml:54 |
| `FASTAPI_CLOUD_TOKEN` | .github/workflows/deploy.yml (CI env) | .github/workflows/deploy.yml:53 |
| `FASTAPI_TIMEOUT_KEEP_ALIVE` | compose.yml service backend | compose.yml:67 |
| `FIRST_SUPERUSER` | .github/workflows/deploy-docker-compose.yml (CI env); .github/workflows/deploy.yml (CI env); compose.override.yml service playwright (+1) | .github/workflows/deploy-docker-compose.yml:23 (+3) |
| `FIRST_SUPERUSER_PASSWORD` | .github/workflows/deploy-docker-compose.yml (CI env); .github/workflows/deploy.yml (CI env); compose.override.yml service playwright (+1) | .github/workflows/deploy-docker-compose.yml:24 (+3) |
| `FRONTEND_HOST` | compose.deploy.yml service backend | compose.deploy.yml:50 |
| `GH_TOKEN` | .github/workflows/bump-pre-commit-hooks.yml (CI env); .github/workflows/create-draft-release.yml (CI env); .github/workflows/pre-commit.yml (CI env) (+1) | .github/workflows/bump-pre-commit-hooks.yml:44 (+3) |
| `GITHUB_CONTEXT` | .github/workflows/bump-pre-commit-hooks.yml (CI env); .github/workflows/create-draft-release.yml (CI env); .github/workflows/issue-manager.yml (CI env) (+2) | .github/workflows/bump-pre-commit-hooks.yml:21 (+4) |
| `MAILPIT_HOST` | compose.override.yml service playwright | compose.override.yml:92 |
| `PATH` | backend/Dockerfile (ENV); frontend/Dockerfile.playwright (ENV) | backend/Dockerfile:39 (+1) |
| `PLAYWRIGHT_BASE_URL` | compose.override.yml service playwright; frontend/playwright.config.ts (read in code) | compose.override.yml:90 (+2) |
| `PLAYWRIGHT_HTML_HOST` | compose.override.yml service playwright | compose.override.yml:94 |
| `POSTGRES_DB` | compose.yml service db | compose.yml:32 |
| `POSTGRES_PASSWORD` | .github/workflows/deploy-docker-compose.yml (CI env); compose.yml service db | .github/workflows/deploy-docker-compose.yml:29 (+1) |
| `PROJECT_NAME` | .github/workflows/deploy-docker-compose.yml (CI env); .github/workflows/deploy.yml (CI env); compose.yml service backend | .github/workflows/deploy-docker-compose.yml:21 (+2) |
| `PUBLISH_COVERAGE` | .github/workflows/test-backend.yml (CI env) | .github/workflows/test-backend.yml:16 |
| `PYTHONUNBUFFERED` | backend/Dockerfile (ENV) | backend/Dockerfile:21 |
| `RELEASE_DATE` | .github/workflows/prepare-release.yml (CI env) | .github/workflows/prepare-release.yml:47 |
| `SECRET_KEY` | .github/workflows/deploy-docker-compose.yml (CI env); .github/workflows/deploy.yml (CI env); compose.yml service backend | .github/workflows/deploy-docker-compose.yml:22 (+2) |
| `SENTRY_DSN` | .github/workflows/deploy-docker-compose.yml (CI env); compose.yml service backend | .github/workflows/deploy-docker-compose.yml:30 (+1) |
| `SMTP_HOST` | .github/workflows/deploy-docker-compose.yml (CI env); compose.yml service backend | .github/workflows/deploy-docker-compose.yml:25 (+1) |
| `SMTP_PASSWORD` | .github/workflows/deploy-docker-compose.yml (CI env); compose.yml service backend | .github/workflows/deploy-docker-compose.yml:27 (+1) |
| `SMTP_USER` | .github/workflows/deploy-docker-compose.yml (CI env); compose.yml service backend | .github/workflows/deploy-docker-compose.yml:26 (+1) |
| `UV_COMPILE_BYTECODE` | backend/Dockerfile (ENV) | backend/Dockerfile:29 |
| `UV_LINK_MODE` | backend/Dockerfile (ENV) | backend/Dockerfile:33 |
| `VERSION` | .github/workflows/create-draft-release.yml (CI env); .github/workflows/prepare-release.yml (CI env) | .github/workflows/create-draft-release.yml:45 (+1) |
| `VITE_API_URL` | .github/workflows/deploy.yml (CI env); backend/Dockerfile (build ARG); compose.override.yml service playwright | .github/workflows/deploy.yml:36 (+2) |

## Not determined

Nothing was left undetermined.
