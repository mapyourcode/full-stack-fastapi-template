---
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: high
sources:
- https://code.claude.com/docs/en/memory
- https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions
- https://cursor.com/docs/context/rules
---

# Using this pack with your AI coding tools (full-stack-fastapi-template)

The pack is the `context/` folder. It does not change anything outside that folder: the steps below are for you to apply if you want them. Start every tool from the index written for it (`context/AGENTS.md`: under a page, it says which pack file answers which kind of question and links the system overview, `context/SYSTEM.md`) and give each service its own notes (`context/services/<service>/CLAUDE.md`).

Tool behaviour below was checked against each tool's documentation on 2026-11-05; if a tool has changed since, its documentation wins.

## Claude Code

Claude Code reads `CLAUDE.md` from the folder it starts in and every folder above it, and the `CLAUDE.md` of a subfolder once it works on a file there. A line `@path` imports another file; relative paths resolve from the file that contains the import. ([docs](https://code.claude.com/docs/en/memory))

1. In your repository's root `CLAUDE.md` (create it if needed), add:

   ```
   @context/AGENTS.md
   ```

2. In each service folder's `CLAUDE.md`, import that service's notes:

   | Service | File to edit | Line to add |
   |---|---|---|
   | fastapi-full-stack-template | `CLAUDE.md` | `@context/services/fastapi-full-stack-template/CLAUDE.md` |
   | app | `backend/CLAUDE.md` | `@../context/services/app/CLAUDE.md` |
   | frontend | `frontend/CLAUDE.md` | `@../context/services/frontend/CLAUDE.md` |

If your repository already uses `AGENTS.md`, a `CLAUDE.md` containing `@AGENTS.md` lets both share one file. ([docs](https://code.claude.com/docs/en/memory))

## GitHub Copilot

Copilot reads repository-wide instructions from `.github/copilot-instructions.md` and path-specific ones from `.github/instructions/<name>.instructions.md` files whose front matter has `applyTo` globs. It also reads `AGENTS.md` files anywhere in the repository. ([docs](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions))

1. Add to `.github/copilot-instructions.md`:

   ```markdown
   This repository is described in `context/`. Read `context/AGENTS.md` first: it says which file answers which question. The system on a page is `context/SYSTEM.md`; per-service notes are in `context/services/`.
   ```

2. For each service, create `.github/instructions/<service>.instructions.md` with this front matter and the content of that service's notes:

   | Service | File | Front matter |
   |---|---|---|
   | fastapi-full-stack-template | `.github/instructions/fastapi-full-stack-template.instructions.md` | `applyTo: "**"` |
   | app | `.github/instructions/app.instructions.md` | `applyTo: "backend/**"` |
   | frontend | `.github/instructions/frontend.instructions.md` | `applyTo: "frontend/**"` |

## Cursor

Cursor reads project rules from `.cursor/rules/*.mdc` files (a plain `.md` file there is ignored). Front matter `alwaysApply: true` always includes a rule; `globs` with `alwaysApply: false` attaches it when a matching file is in context. Cursor also reads `AGENTS.md`. ([docs](https://cursor.com/docs/context/rules))

1. Create `.cursor/rules/system.mdc`:

   ```markdown
   ---
   description: How this system fits together
   alwaysApply: true
   ---
   Read `context/AGENTS.md` before changing code: it says which pack file answers which question. The system on a page is `context/SYSTEM.md`; per-service notes are in `context/services/`.
   ```

2. For each service, create `.cursor/rules/<service>.mdc` with the content of its notes:

   | Service | File | Front matter |
   |---|---|---|
   | fastapi-full-stack-template | `.cursor/rules/fastapi-full-stack-template.mdc` | `globs: **`, `alwaysApply: false` |
   | app | `.cursor/rules/app.mdc` | `globs: backend/**`, `alwaysApply: false` |
   | frontend | `.cursor/rules/frontend.mdc` | `globs: frontend/**`, `alwaysApply: false` |

## Keeping it current

Every file in the pack says when it was generated. When the code changes, generate the pack again; the lines above point at the pack's files, so they keep working.
