---
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: high
sources:
- backend/app/api/main.py
- backend/app/api/routes/items.py
- backend/app/api/routes/login.py
- backend/app/api/routes/private.py
- backend/app/api/routes/users.py
- backend/app/api/routes/utils.py
- backend/app/main.py
- backend/pyproject.toml
- frontend/package.json
- package.json
- packages/react-email/package.json
---

# Services

4 units found from their manifests; 1 exposes HTTP endpoints (23 in total), grouped below by area (the first part of the address). Every row cites the file and line it was read from; the full evidence is in `index.json` beside this file.

## Inventory

| Unit | Kind | Path | Language | Frameworks | Endpoints | Source |
|---|---|---|---|---|---|---|
| fastapi-full-stack-template | package | `.` | JavaScript | - | 0 | package.json:2 |
| app | service | `backend` | Python | fastapi | 23 | backend/pyproject.toml:2 (+1) |
| frontend | package | `frontend` | TypeScript | - | 0 | frontend/package.json:2 |
| emails | package | `packages/react-email` | TypeScript | - | 0 | packages/react-email/package.json:2 |

## Endpoints

### app (23)

| Area | Endpoints |
|---|---|
| [users](#area-app-users) | 10 |
| [items](#area-app-items) | 5 |
| [login](#area-app-login) | 2 |
| [utils](#area-app-utils) | 2 |
| [password-recovery](#area-app-password-recovery) | 1 |
| [password-recovery-html-content](#area-app-password-recovery-html-content) | 1 |
| [private](#area-app-private) | 1 |
| [reset-password](#area-app-reset-password) | 1 |

<a id="area-app-users"></a>

#### app · users (10)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| GET | `/api/v1/users` | fastapi | high | backend/app/api/routes/users.py:33 (+2) |
| POST | `/api/v1/users` | fastapi | high | backend/app/api/routes/users.py:55 (+2) |
| DELETE | `/api/v1/users/me` | fastapi | high | backend/app/api/routes/users.py:132 (+2) |
| GET | `/api/v1/users/me` | fastapi | high | backend/app/api/routes/users.py:124 (+2) |
| PATCH | `/api/v1/users/me` | fastapi | high | backend/app/api/routes/users.py:81 (+2) |
| PATCH | `/api/v1/users/me/password` | fastapi | high | backend/app/api/routes/users.py:103 (+2) |
| POST | `/api/v1/users/signup` | fastapi | high | backend/app/api/routes/users.py:146 (+2) |
| DELETE | `/api/v1/users/{user_id}` | fastapi | high | backend/app/api/routes/users.py:214 (+2) |
| GET | `/api/v1/users/{user_id}` | fastapi | high | backend/app/api/routes/users.py:162 (+2) |
| PATCH | `/api/v1/users/{user_id}` | fastapi | high | backend/app/api/routes/users.py:183 (+2) |

<a id="area-app-items"></a>

#### app · items (5)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| GET | `/api/v1/items` | fastapi | high | backend/app/api/routes/items.py:13 (+2) |
| POST | `/api/v1/items` | fastapi | high | backend/app/api/routes/items.py:61 (+2) |
| DELETE | `/api/v1/items/{id}` | fastapi | high | backend/app/api/routes/items.py:99 (+2) |
| GET | `/api/v1/items/{id}` | fastapi | high | backend/app/api/routes/items.py:48 (+2) |
| PUT | `/api/v1/items/{id}` | fastapi | high | backend/app/api/routes/items.py:75 (+2) |

<a id="area-app-login"></a>

#### app · login (2)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| POST | `/api/v1/login/access-token` | fastapi | high | backend/app/api/routes/login.py:23 (+2) |
| POST | `/api/v1/login/test-token` | fastapi | high | backend/app/api/routes/login.py:45 (+2) |

<a id="area-app-utils"></a>

#### app · utils (2)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| GET | `/api/v1/utils/health-check` | fastapi | high | backend/app/api/routes/utils.py:29 (+2) |
| POST | `/api/v1/utils/test-email` | fastapi | high | backend/app/api/routes/utils.py:12 (+2) |

<a id="area-app-password-recovery"></a>

#### app · password-recovery (1)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| POST | `/api/v1/password-recovery/{email}` | fastapi | high | backend/app/api/routes/login.py:53 (+2) |

<a id="area-app-password-recovery-html-content"></a>

#### app · password-recovery-html-content (1)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| POST | `/api/v1/password-recovery-html-content/{email}` | fastapi | high | backend/app/api/routes/login.py:101 (+2) |

<a id="area-app-private"></a>

#### app · private (1)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| POST | `/api/v1/private/users` | fastapi | high | backend/app/api/routes/private.py:23 (+2) |

<a id="area-app-reset-password"></a>

#### app · reset-password (1)

| Method | Path | Framework | Confidence | Source |
|---|---|---|---|---|
| POST | `/api/v1/reset-password` | fastapi | high | backend/app/api/routes/login.py:77 (+2) |

## Endpoints marked as needing no login (6)

Each of these routes sits under a decorator or attribute that marks it open to callers who are not logged in. A guard named beside the mark still applies, and a handler may check a token of its own: read the cited lines. Routes a library adds at run time are not listed, and nothing is said here about how the other routes are protected.

| Method | Path | Mark | Guards beside it | Source |
|---|---|---|---|---|
| POST | `/api/v1/login/access-token` | `no login dependency` (FastAPI: none of the route's dependencies reads a credential) | none | backend/app/api/routes/login.py:23 |
| POST | `/api/v1/password-recovery/{email}` | `no login dependency` (FastAPI: none of the route's dependencies reads a credential) | none | backend/app/api/routes/login.py:53 |
| POST | `/api/v1/private/users` | `no login dependency` (FastAPI: none of the route's dependencies reads a credential) | none | backend/app/api/routes/private.py:23 |
| POST | `/api/v1/reset-password` | `no login dependency` (FastAPI: none of the route's dependencies reads a credential) | none | backend/app/api/routes/login.py:77 |
| POST | `/api/v1/users/signup` | `no login dependency` (FastAPI: none of the route's dependencies reads a credential) | none | backend/app/api/routes/users.py:146 |
| GET | `/api/v1/utils/health-check` | `no login dependency` (FastAPI: none of the route's dependencies reads a credential) | none | backend/app/api/routes/utils.py:29 |

## FastAPI login dependencies (23 endpoints)

FastAPI has no login mark: a route is protected by the dependencies it runs (its parameters, the decorator's `dependencies=`, its router, each `include_router` that mounts it, the app). Each was followed to its definition; one that reads a credential (a `fastapi.security` scheme, `Security()`, a credential header or cookie) counts as a login check. Read the cited lines.

| Login check | Dependency | Attached on | Endpoints | Source |
|---|---|---|---|---|
| a dependency reads a credential | `CurrentUser` | parameter | 12 | backend/app/api/routes/items.py:15 (+1) |
| a dependency reads a credential | `get_current_active_superuser` | route | 5 | backend/app/api/routes/login.py:102 (+1) |
| no dependency reads a credential | none | - | 6 | backend/app/api/routes/login.py:23 |

## Not determined

Nothing was left undetermined.

## Coverage

- Files in the repository: 247
- Source files parsed: 28 python, 96 typescript
- Source files skipped: 27 tests, 1 type declarations
- Files with syntax the parser could not fully read: 0
