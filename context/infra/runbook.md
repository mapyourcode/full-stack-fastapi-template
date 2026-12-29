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

# Runbook

How this repository is built, tested, run and deployed, taken from its own scripts, Makefiles, container files and CI pipelines. Commands are quoted as written. Commands marked *derived* were put together from a file's location (for example `docker build -f <Dockerfile>`), not copied.

## Get started (3 commands)

From a fresh clone, in order. Each is a command this repository declares itself; a step it does not declare is left out.

| Step | Command | Source |
|---|---|---|
| Install | `uv sync` | development.md:16 |
| Run | `uv run bash scripts/prestart.sh` | development.md:17 |
| Deploy | `uv run fastapi deploy` | .github/workflows/deploy.yml:51 |

## Every command

Grouped by what each one does.

### Install dependencies (7)

| Command | Where | Source |
|---|---|---|
| `bun ci` | CI job `deploy` in .github/workflows/deploy.yml, step "Install frontend dependencies" | .github/workflows/deploy.yml:31 |
| `bun ci` | CI job `merge-playwright-reports` in .github/workflows/playwright.yml, step "Install dependencies" | .github/workflows/playwright.yml:108 |
| `uv sync --all-packages` | CI job `pre-commit` in .github/workflows/pre-commit.yml, step "Install backend dependencies" | .github/workflows/pre-commit.yml:57 |
| `bun ci` | CI job `pre-commit` in .github/workflows/pre-commit.yml, step "Install frontend dependencies" | .github/workflows/pre-commit.yml:59 |
| `bun ci` | CI job `test-playwright` in .github/workflows/playwright.yml, in frontend | .github/workflows/playwright.yml:74 |
| `bun install` | development.md code block | development.md:29 |
| `uv run prek install -f` | development.md code block | development.md:119 |

### Build (9)

| Command | Where | Source |
|---|---|---|
| `docker compose -f compose.yml -f compose.deploy.yml build` | CI job `deploy` in .github/workflows/deploy-docker-compose.yml, step "Build" | .github/workflows/deploy-docker-compose.yml:37 |
| `bun run --filter frontend build` | CI job `deploy` in .github/workflows/deploy.yml, step "Build frontend" | .github/workflows/deploy.yml:33 |
| `docker compose build` | CI job `test-docker-compose` in .github/workflows/test-docker-compose.yml | .github/workflows/test-docker-compose.yml:21 |
| `docker compose build` | CI job `test-playwright` in .github/workflows/playwright.yml | .github/workflows/playwright.yml:77 |
| `docker build -f backend/Dockerfile backend` *(derived)* | container image backend/Dockerfile | backend/Dockerfile:19 |
| `docker build -f frontend/Dockerfile.playwright frontend` *(derived)* | container image frontend/Dockerfile.playwright | frontend/Dockerfile.playwright:1 |
| `bun run build` | development.md code block | development.md:50 |
| `tsc -p tsconfig.build.json && vite build` | npm script `build` in frontend/package.json | frontend/package.json:8 |
| `email build` | npm script `build` in packages/react-email/package.json | packages/react-email/package.json:6 |

### Test (8)

| Command | Where | Source |
|---|---|---|
| `bunx playwright merge-reports --reporter html ./all-blob-reports` | CI job `merge-playwright-reports` in .github/workflows/playwright.yml, step "Merge into HTML Report", in frontend | .github/workflows/playwright.yml:116 |
| `curl http://localhost:8000/api/v1/utils/health-check` | CI job `test-docker-compose` in .github/workflows/test-docker-compose.yml, step "Test backend is up" | .github/workflows/test-docker-compose.yml:26 |
| `curl http://localhost:8000` | CI job `test-docker-compose` in .github/workflows/test-docker-compose.yml, step "Test frontend is up" | .github/workflows/test-docker-compose.yml:28 |
| `docker compose run --rm playwright bunx playwright test --fail-on-flaky-tests --trace=retain-on-failure --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}` | CI job `test-playwright` in .github/workflows/playwright.yml, step "Run Playwright tests" | .github/workflows/playwright.yml:81 |
| `bunx playwright test --ui` | npm script `test:ui` in frontend/package.json | frontend/package.json:13 |
| `bun run --filter frontend test:ui` | npm script `test:ui` in package.json | package.json:12 |
| `bunx playwright test` | npm script `test` in frontend/package.json | frontend/package.json:12 |
| `bun run --filter frontend test` | npm script `test` in package.json | package.json:11 |

### Lint and check (4)

| Command | Where | Source |
|---|---|---|
| `total=$(uv run coverage report --format=total --precision=2 --fail-under=0)` | CI job `test-backend` in .github/workflows/test-backend.yml, step "Generate coverage summary", in backend | .github/workflows/test-backend.yml:43 |
| `biome check --write --unsafe --no-errors-on-unmatched --files-ignore-unknown=true ./` | npm script `lint` in frontend/package.json | frontend/package.json:9 |
| `bun run --filter frontend lint` | npm script `lint` in package.json | package.json:10 |
| `biome check --write --unsafe --no-errors-on-unmatched --files-ignore-unknown=true ./` | npm script `lint` in packages/react-email/package.json | packages/react-email/package.json:8 |

### Run (29)

| Command | Where | Source |
|---|---|---|
| `uv run prek update --freeze --cooldown-days 7` | CI job `bump-pre-commit-hooks` in .github/workflows/bump-pre-commit-hooks.yml, step "Bump pre-commit hooks" | .github/workflows/bump-pre-commit-hooks.yml:38 |
| `docker compose -f compose.yml -f compose.deploy.yml up -d` | CI job `deploy` in .github/workflows/deploy-docker-compose.yml, step "Start application" | .github/workflows/deploy-docker-compose.yml:41 |
| `uv run bash scripts/prestart.sh` | CI job `deploy` in .github/workflows/deploy.yml, step "Prepare database", in backend | .github/workflows/deploy.yml:42 |
| `uv run prek run --from-ref origin/${GITHUB_BASE_REF} --to-ref HEAD --show-diff-on-failure` | CI job `pre-commit` in .github/workflows/pre-commit.yml, step "Run prek - pre-commit" | .github/workflows/pre-commit.yml:62 |
| `docker compose up -d --wait db mailpit` | CI job `test-backend` in .github/workflows/test-backend.yml | .github/workflows/test-backend.yml:33 |
| `uv run coverage report --fail-under=90` | CI job `test-backend` in .github/workflows/test-backend.yml, step "Coverage report", in backend | .github/workflows/test-backend.yml:68 |
| `uv run bash scripts/prestart.sh` | CI job `test-backend` in .github/workflows/test-backend.yml, step "Migrate DB", in backend | .github/workflows/test-backend.yml:35 |
| `uv run bash scripts/tests-start.sh "Coverage for ${{ github.sha }}"` | CI job `test-backend` in .github/workflows/test-backend.yml, step "Run tests", in backend | .github/workflows/test-backend.yml:38 |
| `docker compose run --rm backend bash scripts/prestart.sh` | CI job `test-docker-compose` in .github/workflows/test-docker-compose.yml | .github/workflows/test-docker-compose.yml:23 |
| `docker compose up -d --wait backend adminer` | CI job `test-docker-compose` in .github/workflows/test-docker-compose.yml | .github/workflows/test-docker-compose.yml:24 |
| `docker compose run --rm backend bash scripts/prestart.sh` | CI job `test-playwright` in .github/workflows/playwright.yml | .github/workflows/playwright.yml:79 |
| `docker compose -f compose.deploy.yml up` *(derived)* | compose file compose.deploy.yml | compose.deploy.yml:3 |
| `docker compose -f compose.override.yml up` *(derived)* | compose file compose.override.yml | compose.override.yml:3 |
| `docker compose up` *(derived)* | compose file compose.yml | compose.yml:3 |
| `["fastapi", "run", "--workers", "4"]` | container start command in backend/Dockerfile | backend/Dockerfile:65 |
| `docker compose up -d db mailpit` | development.md code block | development.md:10 |
| `uv run bash scripts/prestart.sh` | development.md code block | development.md:17 |
| `uv run fastapi dev` | development.md code block | development.md:23 |
| `bun run dev` | development.md code block | development.md:30 |
| `docker compose run --rm backend bash scripts/prestart.sh` | development.md code block | development.md:60 |
| `docker compose watch` | development.md code block | development.md:61 |
| `docker compose watch` | development.md code block | development.md:97 |
| `uv run prek run --all-files` | development.md code block | development.md:137 |
| `vite` | npm script `dev` in frontend/package.json | frontend/package.json:7 |
| `bun run --filter frontend dev` | npm script `dev` in package.json | package.json:9 |
| `email dev --port 3333` | npm script `dev` in packages/react-email/package.json | packages/react-email/package.json:7 |
| `bun run --filter emails dev` | npm script `email:dev` in package.json | package.json:13 |
| `bun run --filter emails export` | npm script `email:export` in package.json | package.json:14 |
| `vite preview` | npm script `preview` in frontend/package.json | frontend/package.json:10 |

### Deploy and release (4)

| Command | Where | Source |
|---|---|---|
| `docker compose -f compose.yml -f compose.deploy.yml run --rm backend bash scripts/prestart.sh` | CI job `deploy` in .github/workflows/deploy-docker-compose.yml, step "Prepare database" | .github/workflows/deploy-docker-compose.yml:39 |
| `uv run fastapi deploy` | CI job `deploy` in .github/workflows/deploy.yml, step "Deploy to FastAPI Cloud" | .github/workflows/deploy.yml:51 |
| `git config user.name "pr-push[bot]"` | CI job `pre-commit` in .github/workflows/pre-commit.yml, step "Commit and push changes" | .github/workflows/pre-commit.yml:80 |
| `uv run python scripts/prepare_release.py prepare "$BUMP" --date "$RELEASE_DATE"` | CI job `prepare-release` in .github/workflows/prepare-release.yml, step "Prepare release" | .github/workflows/prepare-release.yml:48 |

### Other commands (11)

| Command | Where | Source |
|---|---|---|
| `docker compose down -v --remove-orphans` | CI job `test-backend` in .github/workflows/test-backend.yml | .github/workflows/test-backend.yml:32 |
| `docker compose down -v --remove-orphans` | CI job `test-backend` in .github/workflows/test-backend.yml | .github/workflows/test-backend.yml:40 |
| `docker compose down -v --remove-orphans` | CI job `test-docker-compose` in .github/workflows/test-docker-compose.yml | .github/workflows/test-docker-compose.yml:22 |
| `docker compose down -v --remove-orphans` | CI job `test-docker-compose` in .github/workflows/test-docker-compose.yml | .github/workflows/test-docker-compose.yml:29 |
| `bash scripts/generate-client.sh` | CI job `test-playwright` in .github/workflows/playwright.yml | .github/workflows/playwright.yml:76 |
| `docker compose down -v --remove-orphans` | CI job `test-playwright` in .github/workflows/playwright.yml | .github/workflows/playwright.yml:78 |
| `docker compose down -v --remove-orphans` | CI job `test-playwright` in .github/workflows/playwright.yml | .github/workflows/playwright.yml:82 |
| `uv sync` | CI job `test-playwright` in .github/workflows/playwright.yml, in backend | .github/workflows/playwright.yml:72 |
| `uv sync` | development.md code block | development.md:16 |
| `email export --outDir ../../backend/app/email-templates` | npm script `export` in packages/react-email/package.json | packages/react-email/package.json:9 |
| `openapi-ts` | npm script `generate-client` in frontend/package.json | frontend/package.json:11 |

Grouping into install / build / test / lint / run / deploy is by the words in each script or step name, so a command can sit in a neighbouring group.
