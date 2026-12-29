---
service: frontend
path: frontend
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: high
sources:
- .pre-commit-config.yaml
- frontend/Dockerfile.playwright
- frontend/biome.json
- frontend/package.json
- frontend/src/client/core/params.gen.ts
- frontend/src/client/core/pathSerializer.gen.ts
- frontend/src/client/core/types.gen.ts
- frontend/src/components/Admin/AddUser.tsx
- frontend/src/components/Admin/EditUser.tsx
- frontend/src/routeTree.gen.ts
sources_total: 11
---

# frontend: working notes

Code in `frontend` (TypeScript; no web framework detected). Declared in frontend/package.json:2. Every line below cites the file it comes from; the whole system is in [SYSTEM.md](../../SYSTEM.md).

## Conventions to follow

- Biome: `frontend/biome.json`
- TypeScript compiler settings: `frontend/tsconfig.json`
- pre-commit hooks: `.pre-commit-config.yaml`
- Follow these files rather than general habits; nearer folders override farther ones.

## How to test

- Tests use Playwright (frontend/package.json:53).
- Tests live in `frontend/tests`.
- Run: `bunx playwright test` (npm script `test` in frontend/package.json, frontend/package.json:12)
- Run: `bunx playwright test --ui` (npm script `test:ui` in frontend/package.json, frontend/package.json:13)

## Build and run

- run: `vite` (frontend/package.json:7)
- run: `vite preview` (frontend/package.json:10)
- build: `tsc -p tsconfig.build.json && vite build` (frontend/package.json:8)
- build: `docker build -f frontend/Dockerfile.playwright frontend` (frontend/Dockerfile.playwright:1)
- lint: `biome check --write --unsafe --no-errors-on-unmatched --files-ignore-unknown=true ./` (frontend/package.json:9)
- other: `openapi-ts` (frontend/package.json:11)
- Runs as the container image `frontend/Dockerfile.playwright` (frontend/Dockerfile.playwright:1)

## Talks to

- No call, outside system or event was found for this unit.

## Settings (names only)

Set in build, container, compose or deployment files: `CI`, `PATH`, `PLAYWRIGHT_BASE_URL`

## Screens (8)

- `/` (frontend/src/routeTree.gen.ts:68)
- `/admin` (frontend/src/routeTree.gen.ts:73)
- `/items` (frontend/src/routeTree.gen.ts:74)
- `/login` (frontend/src/routeTree.gen.ts:69)
- `/recover-password` (frontend/src/routeTree.gen.ts:70)
- `/reset-password` (frontend/src/routeTree.gen.ts:71)
- `/settings` (frontend/src/routeTree.gen.ts:75)
- `/signup` (frontend/src/routeTree.gen.ts:72)

## Business rules enforced here (read from the code)

- ArrayStyle: one of form, spaceDelimited, pipeDelimited (frontend/src/client/core/pathSerializer.gen.ts:18)
- HttpMethod: one of connect, delete, get, head, options, patch, post, put, trace (frontend/src/client/core/types.gen.ts:6)
- MatrixStyle: one of label, matrix, simple (frontend/src/client/core/pathSerializer.gen.ts:20)
- ObjectStyle: one of form, deepObject (frontend/src/client/core/pathSerializer.gen.ts:21)
- Slot: one of body, headers, path, query (frontend/src/client/core/params.gen.ts:3)
- email: email address; required (frontend/src/components/Admin/AddUser.tsx:36)
- full_name: text; optional (frontend/src/components/Admin/AddUser.tsx:37)
- password: text; at least 8 characters; required (frontend/src/components/Admin/AddUser.tsx:38)
- More in [business/rules.md](../../business/rules.md)

## Domain terms defined here

- **ArrayStyle** (frontend/src/client/core/pathSerializer.gen.ts:18)
- **HttpMethod** (frontend/src/client/core/types.gen.ts:6)
- **MatrixStyle** (frontend/src/client/core/pathSerializer.gen.ts:20)
- **ObjectStyle** (frontend/src/client/core/pathSerializer.gen.ts:21)
- **Slot** (frontend/src/client/core/params.gen.ts:3)
