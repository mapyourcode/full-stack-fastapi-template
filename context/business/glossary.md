---
layer: business
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: medium
sources:
- backend/app/core/config.py
- backend/app/models.py
- frontend/src/client/core/params.gen.ts
- frontend/src/client/core/pathSerializer.gen.ts
- frontend/src/client/core/types.gen.ts
- frontend/src/components/Admin/AddUser.tsx
- frontend/src/components/Admin/EditUser.tsx
- frontend/src/components/Items/AddItem.tsx
- frontend/src/components/Items/EditItem.tsx
- frontend/src/components/UserSettings/ChangePassword.tsx
- frontend/src/components/UserSettings/UserInformation.tsx
- frontend/src/routes/login.tsx
- frontend/src/routes/recover-password.tsx
- frontend/src/routes/reset-password.tsx
- frontend/src/routes/signup.tsx
---

# Glossary

7 domain terms: entities and aggregates in domain or model folders, database models, and fixed value lists, with where each is defined. Descriptions are the code's own doc comments; a term without one is left blank rather than guessed.

| Term | Kind | Meaning (from the code) | Values | Defined in |
|---|---|---|---|---|
| **ArrayStyle** | enum | - | form, spaceDelimited, pipeDelimited | frontend/src/client/core/pathSerializer.gen.ts:18 |
| **HttpMethod** | enum | - | connect, delete, get, head, options, patch, post, put, trace | frontend/src/client/core/types.gen.ts:6 |
| **Item** | table | - | - | backend/app/models.py:87 |
| **MatrixStyle** | enum | - | label, matrix, simple | frontend/src/client/core/pathSerializer.gen.ts:20 |
| **ObjectStyle** | enum | - | form, deepObject | frontend/src/client/core/pathSerializer.gen.ts:21 |
| **Slot** | enum | - | body, headers, path, query | frontend/src/client/core/params.gen.ts:3 |
| **User** | table | - | - | backend/app/models.py:51 |
