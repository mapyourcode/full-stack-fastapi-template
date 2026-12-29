---
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: medium
sources:
- backend/app/models.py
- backend/pyproject.toml
- frontend/package.json
- package.json
- packages/react-email/package.json
---

# full-stack-fastapi-template: system on a page

## What this software is

Not determined: the README and manifest give no description.

## In numbers

4 code units (1 JavaScript, 1 Python, 2 TypeScript); 1 of them exposes 23 endpoints (23 HTTP). 1 data store with 2 tables; 2 columns look like personal data and 1 column holds credentials. Built and deployed with 14 CI pipelines, 10 compose services, 2 container images; 1 named environment. 0 call paths between units; outside systems found in the code (called, configured or only declared as a package; integration/interfaces.md): PostgreSQL, SMTP email server, Sentry. 57 business rules found in the code (read from the code) and 7 glossary terms. 8 screens (frontend 8).

Every statement here cites the file and line it comes from (`_meta/system.json` has the full evidence). Details are in the layer files linked below.

## Where to look in this pack

Each file below lists every item it covers, with the file and line in the code it was read from. Open the matching file, or search inside `context/`, before searching the whole codebase; then confirm in the cited lines.

| Question | File | Lists |
|---|---|---|
| Adding a field to a table, or what a change breaks: which endpoints write or read the table | [`context/data/access.md`](data/access.md) | every one found |
| The table's definition and the code named after it (model, serializers, presenters) | [`context/data/schema.md`](data/schema.md) | 2 tables |
| Endpoints and routes: what exists, which file handles a request | [`context/services/index.md`](services/index.md) | 23 endpoints |
| Code units, services and workers; what each depends on | [`context/services/index.md`](services/index.md) | 4 code units |
| Personal data and credentials: which columns hold them | [`context/data/pii.md`](data/pii.md) | 2 personal-data columns |
| Outside systems, calls between services, events and who publishes or listens | [`context/integration/interfaces.md`](integration/interfaces.md) | 3 outside systems |
| AI providers and models the code calls, where prompts are built, guardrails found | [`context/ai-usage.md`](ai-usage.md) | every one found |
| Install, build, test, run and deploy commands | [`context/infra/runbook.md`](infra/runbook.md) | every one found |
| Environments, container images, pipelines and setting names | [`context/infra/environments.md`](infra/environments.md) | every one found |
| Screens people use, and the file that declares each | [`context/experience/screens.md`](experience/screens.md) | 8 screens |
| Rules the code enforces, and domain terms | [`context/business/rules.md`](business/rules.md) | 57 rules |
| What the team's own notes (CLAUDE.md, AGENTS.md, README, docs) say that the code does not, and the reverse | [`context/notes-check.md`](notes-check.md) | every one found |

## Main areas

Endpoints grouped by the first part of their address; every endpoint is listed under its area in [services/index.md](services/index.md).

| Service | Area | Endpoints |
|---|---|---|
| app | users | 10 |
| app | items | 5 |
| app | login | 2 |
| app | utils | 2 |
| app | password-recovery | 1 |
| app | password-recovery-html-content | 1 |
| app | private | 1 |
| app | reset-password | 1 |

## Map

```mermaid
flowchart LR
  subgraph n_lang_Python["Python"]
    n_unit_app_backend["app<br/>23 endpoints · container"]
  end
  n_store_sqlalchemy__backend_app_[("sqlalchemy (backend/app)<br/>unknown · 2 tables")]
  n_unit_app_backend -. schema .-> n_store_sqlalchemy__backend_app_
```

Boxes are services (with their endpoint count) and packages that define a data store or take part in a call; cylinders are data stores. A solid arrow is a call from one unit to another (label: protocol, when known); a dotted arrow means the store's schema file sits inside that unit's folder. Outside systems are listed in [integration/interfaces.md](integration/interfaces.md).

## Layers

| Layer | Status | Confidence | Not determined | Files |
|---|---|---|---|---|
| business | read | medium | 0 | [business/glossary.md](business/glossary.md), [business/rules.md](business/rules.md) |
| experience | read | high | 0 | [experience/components.md](experience/components.md), [experience/screens.md](experience/screens.md) |
| services | read | high | 0 | [services/index.md](services/index.md) |
| data | read | high | 0 | [data/pii.md](data/pii.md), [data/schema.md](data/schema.md) |
| integration | read | high | 0 | [integration/dependency-map.md](integration/dependency-map.md), [integration/interfaces.md](integration/interfaces.md) |
| infra | read | high | 0 | [infra/environments.md](infra/environments.md), [infra/runbook.md](infra/runbook.md) |

## Services

| Service | Path | Language | Frameworks | Endpoints | Source |
|---|---|---|---|---|---|
| app | `backend` | Python | fastapi | 23 | backend/pyproject.toml:2 |

3 other units expose no endpoints (libraries, workers, tools); see [services/index.md](services/index.md).

## Data

| Store | Database | Tables | Personal-data fields | Defined in | Source |
|---|---|---|---|---|---|
| sqlalchemy (backend/app) | unknown | 2 | 2 | app | backend/app/models.py:87 |

Personal data by kind: contact 1, name 1. Tagged from column names only; see [data/pii.md](data/pii.md).

## How the parts connect

Libraries each unit builds on, the data it uses and how it runs, joined across layers. "(likely)" marks a link inferred from a shared name rather than proven by a reference; every link and its source is in [_meta/links.json](_meta/links.json).

| Unit | Depends on | Data it uses | Runs as |
|---|---|---|---|
| app | - | sqlalchemy (backend/app) | backend/Dockerfile |
| fastapi-full-stack-template | - | - | compose.override.yml#playwright, compose.yml#backend |
| frontend | - | - | frontend/Dockerfile.playwright |

## Calls and outside systems

No call from one unit to another was found.

Which unit uses which outside system, and events and topics: [integration/interfaces.md](integration/interfaces.md); as a diagram: [integration/dependency-map.md](integration/dependency-map.md).

## Screens

Areas are the first part of the address, as on the screens page; an app with fewer than 8 screens of a kind lists them instead.

| App | Screens | Areas |
|---|---|---|
| frontend | 8 | [(root)](experience/screens.md#screens-frontend-spa-route-root) 1, [admin](experience/screens.md#screens-frontend-spa-route-admin) 1, [items](experience/screens.md#screens-frontend-spa-route-items) 1, [login](experience/screens.md#screens-frontend-spa-route-login) 1, [recover-password](experience/screens.md#screens-frontend-spa-route-recover-password) 1, [reset-password](experience/screens.md#screens-frontend-spa-route-reset-password) 1, 2 more areas (2) |

All screens, with sources: [experience/screens.md](experience/screens.md).

## Build and deploy

| What | How many |
|---|---|
| CI pipeline | 14 |
| compose service | 10 |
| container image | 2 |

Named environments: `deploy` (compose.deploy.yml:1).

Details: [infra/environments.md](infra/environments.md). How to build, test, run and deploy (72 commands): [infra/runbook.md](infra/runbook.md).

Linked to code units: 2 units with a container image in its folder.

## Not determined

Nothing was left undetermined by the layers that were read.
