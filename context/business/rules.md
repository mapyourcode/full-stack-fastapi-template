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

# Business rules

57 rules found in the code. Each is written from what the code says and cites the line that enforces it. They are listed as read from the code. The code shows what is enforced, not what the business intends.

## Things the system refuses to do (2)

Each row is an error the code raises to stop an action, with its message as written.

| Rule (message in the code) | Where | Source |
|---|---|---|
| checked by _set_default_emails_from() | _set_default_emails_from() | backend/app/core/config.py:51 |
| checked by _enforce_non_default_secrets() | _enforce_non_default_secrets() | backend/app/core/config.py:79 |

## Required fields and limits (50)

Checks applied to data coming in (forms, API requests, commands).

| Applies to | Field | Rule | Message | Source |
|---|---|---|---|---|
| formSchema | `email` | email address; required | - | frontend/src/components/Admin/AddUser.tsx:36 |
| formSchema | `full_name` | text; optional | - | frontend/src/components/Admin/AddUser.tsx:37 |
| formSchema | `password` | text; at least 8 characters; required | - | frontend/src/components/Admin/AddUser.tsx:38 |
| formSchema | `confirm_password` | text; at least 1 characters; required | - | frontend/src/components/Admin/AddUser.tsx:42 |
| formSchema | `is_superuser` | true/false; required | - | frontend/src/components/Admin/AddUser.tsx:45 |
| formSchema | `is_active` | true/false; required | - | frontend/src/components/Admin/AddUser.tsx:46 |
| formSchema | `email` | email address; required | - | frontend/src/components/Admin/EditUser.tsx:36 |
| formSchema | `full_name` | text; optional | - | frontend/src/components/Admin/EditUser.tsx:37 |
| formSchema | `password` | text; at least 8 characters; optional | - | frontend/src/components/Admin/EditUser.tsx:38 |
| formSchema | `confirm_password` | text; optional | - | frontend/src/components/Admin/EditUser.tsx:43 |
| formSchema | `is_superuser` | true/false; optional | - | frontend/src/components/Admin/EditUser.tsx:44 |
| formSchema | `is_active` | true/false; optional | - | frontend/src/components/Admin/EditUser.tsx:45 |
| formSchema | `title` | text; at least 1 characters; required | - | frontend/src/components/Items/AddItem.tsx:34 |
| formSchema | `description` | text; optional | - | frontend/src/components/Items/AddItem.tsx:35 |
| formSchema | `title` | text; at least 1 characters; required | - | frontend/src/components/Items/EditItem.tsx:34 |
| formSchema | `description` | text; optional | - | frontend/src/components/Items/EditItem.tsx:35 |
| formSchema | `current_password` | text; at least 8 characters; required | - | frontend/src/components/UserSettings/ChangePassword.tsx:22 |
| formSchema | `new_password` | text; at least 8 characters; required | - | frontend/src/components/UserSettings/ChangePassword.tsx:26 |
| formSchema | `confirm_password` | text; at least 1 characters; required | - | frontend/src/components/UserSettings/ChangePassword.tsx:30 |
| formSchema | `full_name` | text; at most 30 characters; optional | - | frontend/src/components/UserSettings/UserInformation.tsx:25 |
| formSchema | `email` | email address; required | - | frontend/src/components/UserSettings/UserInformation.tsx:26 |
| formSchema | `username` | email address; required | - | frontend/src/routes/login.tsx:26 |
| formSchema | `password` | text; at least 8 characters; required | - | frontend/src/routes/login.tsx:27 |
| formSchema | `email` | email address; required | - | frontend/src/routes/recover-password.tsx:28 |
| formSchema | `new_password` | text; at least 8 characters; required | - | frontend/src/routes/reset-password.tsx:34 |
| formSchema | `confirm_password` | text; at least 1 characters; required | - | frontend/src/routes/reset-password.tsx:38 |
| formSchema | `email` | email address; required | - | frontend/src/routes/signup.tsx:25 |
| formSchema | `full_name` | text; at least 1 characters; required | - | frontend/src/routes/signup.tsx:26 |
| formSchema | `password` | text; at least 8 characters; required | - | frontend/src/routes/signup.tsx:27 |
| formSchema | `confirm_password` | text; at least 1 characters; required | - | frontend/src/routes/signup.tsx:31 |
| ItemBase | `title` | 1 to 255 characters | - | backend/app/models.py:71 |
| ItemBase | `description` | at most 255 characters | - | backend/app/models.py:72 |
| ItemUpdate | `title` | 1 to 255 characters | - | backend/app/models.py:82 |
| ItemUpdate | `description` | at most 255 characters | - | backend/app/models.py:83 |
| NewPassword | `new_password` | 8 to 128 characters | - | backend/app/models.py:126 |
| searchSchema | `token` | text; required | - | frontend/src/routes/reset-password.tsx:29 |
| Settings | `DATABASE_URL` | checked by _use_psycopg_driver() | - | backend/app/core/config.py:33 |
| UpdatePassword | `current_password` | 8 to 128 characters | - | backend/app/models.py:46 |
| UpdatePassword | `new_password` | 8 to 128 characters | - | backend/app/models.py:47 |
| UserBase | `email` | at most 255 characters | - | backend/app/models.py:14 |
| UserBase | `full_name` | at most 255 characters | - | backend/app/models.py:17 |
| UserCreate | `password` | 8 to 128 characters | - | backend/app/models.py:22 |
| UserRegister | `email` | at most 255 characters | - | backend/app/models.py:26 |
| UserRegister | `password` | 8 to 128 characters | - | backend/app/models.py:27 |
| UserRegister | `full_name` | at most 255 characters | - | backend/app/models.py:28 |
| UserUpdate | `email` | at most 255 characters | - | backend/app/models.py:33 |
| UserUpdate | `full_name` | at most 255 characters | - | backend/app/models.py:36 |
| UserUpdate | `password` | 8 to 128 characters | - | backend/app/models.py:37 |
| UserUpdateMe | `full_name` | at most 255 characters | - | backend/app/models.py:41 |
| UserUpdateMe | `email` | at most 255 characters | - | backend/app/models.py:42 |

## Allowed values (5)

Fixed lists of values (statuses, roles, types).

| Name | Values | Source |
|---|---|---|
| `ArrayStyle` | form, spaceDelimited, pipeDelimited | frontend/src/client/core/pathSerializer.gen.ts:18 |
| `HttpMethod` | connect, delete, get, head, options, patch, post, put, trace | frontend/src/client/core/types.gen.ts:6 |
| `MatrixStyle` | label, matrix, simple | frontend/src/client/core/pathSerializer.gen.ts:20 |
| `ObjectStyle` | form, deepObject | frontend/src/client/core/pathSerializer.gen.ts:21 |
| `Slot` | body, headers, path, query | frontend/src/client/core/params.gen.ts:3 |

## Documents that describe the business

| Document | Kind | Status | Source |
|---|---|---|---|
| Contributing (`CONTRIBUTING.md`) | document | - | CONTRIBUTING.md:1 |
| Full Stack FastAPI Template (`README.md`) | document | - | README.md:1 |

Not read yet: rules expressed only in conditional code (if/else without a domain error), database constraints (see data/schema.md), and rules in documents' prose.
