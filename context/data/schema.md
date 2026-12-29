---
layer: data
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: high
sources:
- backend/app
---

# Data model

1 data store, 2 tables, 12 columns and 1 relationship, read from schema files and migrations. Every row cites the file and line it was read from; full evidence is in `index.json` beside this file. Personal-data fields are listed in `pii.md`.

## Stores

| Store | Read from | Kind | Database | Tables | Source |
|---|---|---|---|---|---|
| sqlalchemy (backend/app) | `backend/app` | sqlalchemy | unknown | 2 | backend/app/models.py:87 |

## sqlalchemy (backend/app)

- 2 mapped class(es); tables as their __tablename__ names them
- 5 Alembic migration file(s) are the history of these tables; not replayed

```mermaid
erDiagram
    user ||--o{ item : "owner_id"
```

### item (model `Item`)

Source: backend/app/models.py:87

| Column | Type | Key | Personal data | Source |
|---|---|---|---|---|
| `title` | str | - | - | backend/app/models.py:71 |
| `description` | str \| None | - | - | backend/app/models.py:72 |
| `id` | UUID | PK | - | backend/app/models.py:88 |
| `created_at` | datetime \| None | - | - | backend/app/models.py:89 |
| `owner_id` | UUID | FK → user | - | backend/app/models.py:90 |

### user (model `User`)

Source: backend/app/models.py:51

| Column | Type | Key | Personal data | Source |
|---|---|---|---|---|
| `email` | EmailStr | - | yes | backend/app/models.py:14 |
| `is_active` | bool | - | - | backend/app/models.py:15 |
| `is_superuser` | bool | - | - | backend/app/models.py:16 |
| `full_name` | str \| None | - | yes | backend/app/models.py:17 |
| `id` | UUID | PK | - | backend/app/models.py:52 |
| `hashed_password` | str | - | - | backend/app/models.py:53 |
| `created_at` | datetime \| None | - | - | backend/app/models.py:54 |


## Not determined

Nothing was left undetermined.

## Coverage

- Files in the repository: 247
- Files read: 5 python (alembic migrations, history of the models), 7 python (sqlalchemy models)
