---
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: medium
sources: []
---

# full-stack-fastapi-template: index for AI coding tools

The `context/` folder describes full-stack-fastapi-template as read from its code on 2026-12-28 by code readers, with an AI model for parts they miss; rows read by AI are marked (engine 0.1.0). Every statement cites a file and line in the repository; what could not be read is listed as not determined, never guessed. Use this folder as the map, then confirm in the cited lines: it is not the code, and the code may have moved on since `generated_at`.

## In numbers

4 code units (1 JavaScript, 1 Python, 2 TypeScript); 1 of them exposes 23 endpoints (23 HTTP). 1 data store with 2 tables; 2 columns look like personal data and 1 column holds credentials. Built and deployed with 14 CI pipelines, 10 compose services, 2 container images; 1 named environment. 0 call paths between units; outside systems found in the code (called, configured or only declared as a package; integration/interfaces.md): PostgreSQL, SMTP email server, Sentry. 57 business rules found in the code (read from the code) and 7 glossary terms. 8 screens (frontend 8).

## Which file answers which question

Open the matching file, or search inside `context/`, before searching the whole codebase. Each lists every item it covers with its source.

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

A machine-readable twin (`.json`) sits beside each file; `context/_meta/system.json` carries the evidence for every statement on the overview page, [`context/SYSTEM.md`](SYSTEM.md) (one page, with a map and the main areas).

## Working notes per service

Before changing code in one of these folders, open its notes: conventions, how to test, commands, the data it owns, who it calls and the rules it enforces.

| Service | Code in | Notes |
|---|---|---|
| fastapi-full-stack-template | `.` | [`context/services/fastapi-full-stack-template/CLAUDE.md`](services/fastapi-full-stack-template/CLAUDE.md) |
| app | `backend` | [`context/services/app/CLAUDE.md`](services/app/CLAUDE.md) |
| frontend | `frontend` | [`context/services/frontend/CLAUDE.md`](services/frontend/CLAUDE.md) |

## Rules

- Cite the pack's own sources (`file:line`) when you use a fact from it, and check the line.
- "not settled", "likely", "only if ...", "on error only" and "not traced" mean exactly that: the code was read, not judged. Do not turn them into certainties.
- Column names tagged as personal data or credentials (`context/data/pii.md`) are listed by name; never copy a value from the database into code, tests, fixtures or logs.
- Do not edit files under `context/`: they are generated and replaced on the next run. Report a wrong fact instead of patching the page.

For people: [`context/README.md`](README.md). Tool setup: [`context/GUIDE.md`](GUIDE.md).
