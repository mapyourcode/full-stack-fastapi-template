---
service: fastapi-full-stack-template
path: .
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: high
sources:
- .env
- .github/workflows/deploy-docker-compose.yml
- .github/workflows/deploy.yml
- .github/workflows/playwright.yml
- .github/workflows/pre-commit.yml
- .github/workflows/test-docker-compose.yml
- .pre-commit-config.yaml
- compose.yml
- development.md
- package.json
---

# fastapi-full-stack-template: working notes

Code in `.` (JavaScript; no web framework detected). Declared in package.json:2. Every line below cites the file it comes from; the whole system is in [SYSTEM.md](../../SYSTEM.md).

## Conventions to follow

- pre-commit hooks: `.pre-commit-config.yaml`
- Follow these files rather than general habits; nearer folders override farther ones.

## How to test

- Tests live in `backend/tests`.
- Tests live in `frontend/tests`.
- Run: `bun run --filter frontend test` (npm script `test` in package.json, package.json:11)
- Run: `curl http://localhost:8000` (CI job `test-docker-compose` in .github/workflows/test-docker-compose.yml, step "Test frontend is up", .github/workflows/test-docker-compose.yml:28)
- Run: `curl http://localhost:8000/api/v1/utils/health-check` (CI job `test-docker-compose` in .github/workflows/test-docker-compose.yml, step "Test backend is up", .github/workflows/test-docker-compose.yml:26)
- Run: `bunx playwright merge-reports --reporter html ./all-blob-reports` (CI job `merge-playwright-reports` in .github/workflows/playwright.yml, step "Merge into HTML Report", in frontend, .github/workflows/playwright.yml:116)
- Run: `docker compose run --rm playwright bunx playwright test --fail-on-flaky-tests --trace=retain-on-failure --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}` (CI job `test-playwright` in .github/workflows/playwright.yml, step "Run Playwright tests", .github/workflows/playwright.yml:81)

## Get started

From a fresh clone, in order; the same steps as [infra/runbook.md](../../infra/runbook.md) lists.

- Install: `uv sync` (development.md:16)
- Run: `uv run bash scripts/prestart.sh` (development.md:17)
- Deploy: `uv run fastapi deploy` (.github/workflows/deploy.yml:51)
- 50 more commands in [infra/runbook.md](../../infra/runbook.md)

## Talks to

- Uses PostgreSQL (database; .env:17)
- Uses SMTP email server (email; .env:11)
- Uses Sentry (observability; compose.yml:65)
- Changing a call, event or contract here can break the units listed above; check them.

## Settings (names only)

Set in build, container, compose or deployment files: `ADMINER_DESIGN`, `CI`, `DATABASE_URL`, `EMAILS_FROM_EMAIL`, `FASTAPI_TIMEOUT_KEEP_ALIVE`, `FIRST_SUPERUSER`, `FIRST_SUPERUSER_PASSWORD`, `FRONTEND_HOST`, `MAILPIT_HOST`, `PLAYWRIGHT_BASE_URL`, `PLAYWRIGHT_HTML_HOST`, `POSTGRES_DB`, `POSTGRES_PASSWORD`, `PROJECT_NAME`, `SECRET_KEY`, `SENTRY_DSN`, `SMTP_HOST`, `SMTP_PASSWORD`, `SMTP_USER`, `VITE_API_URL`

Set only in CI pipeline files, not in the app's: `ARTIFACT_ID`, `BASE_BRANCH`, `BUMP`, `CAN_PUSH`, `DOMAIN`, `FASTAPI_CLOUD_APP_ID`, `FASTAPI_CLOUD_TOKEN`, `GH_TOKEN`, `GITHUB_CONTEXT`, `PUBLISH_COVERAGE`, `RELEASE_DATE`, `VERSION`
