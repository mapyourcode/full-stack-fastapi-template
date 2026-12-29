---
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: medium
sources:
- backend/app/api/routes/items.py
- backend/app/api/routes/private.py
- backend/app/api/routes/users.py
- backend/app/crud.py
---

# Who reads and writes each table

15 endpoints reach 2 tables: 6 write links and 10 read links. Found by a static trace from each endpoint's handler, following function calls by name a few levels deep, to lines that read or write a known table, plus tables whose foreign key cascades a delete (marked 'cascade from'); links reached only inside an error branch or an if block are marked, and the columns a write sets are listed when the statement spells them out; a lead to confirm, not a proof. The full list is in `data/access.json`.

"only if ..." marks a link reached only inside an `if` block, quoted as written in the code (in the function that touches the table, or in a caller on the way to it): whether the request makes that condition true is not read from the code.

| Table | Op | Endpoint | Access line | Via |
|---|---|---|---|---|
| item | write (update) | `POST /api/v1/items` | backend/app/api/routes/items.py:69 | create_item |
| item | write (delete) | `DELETE /api/v1/items/{id}` | backend/app/api/routes/items.py:111 | delete_item |
| item | write (update) | `PUT /api/v1/items/{id}` | backend/app/api/routes/items.py:93 | update_item |
| item | write (delete) | `DELETE /api/v1/users/{user_id}` | backend/app/api/routes/users.py:228 | delete_user |
| item | read (only if current_user.is_superuser) | `GET /api/v1/items` | backend/app/api/routes/items.py:25 | read_items |
| user | write (create) | `POST /api/v1/private/users` | backend/app/api/routes/private.py:35 | create_user |
| user | write (delete) | `DELETE /api/v1/users/{user_id}` | backend/app/api/routes/users.py:230 | delete_user |
| user | read | `POST /api/v1/login/access-token` | backend/app/crud.py:35 | login_access_token -> authenticate -> get_user_by_email |
| user | read | `POST /api/v1/password-recovery-html-content/{email}` | backend/app/crud.py:35 | recover_password_html_content -> get_user_by_email |
| user | read | `POST /api/v1/password-recovery/{email}` | backend/app/crud.py:35 | recover_password -> get_user_by_email |
| user | read | `POST /api/v1/reset-password` | backend/app/crud.py:35 | reset_password -> get_user_by_email |
| user | read | `GET /api/v1/users` | backend/app/api/routes/users.py:46 | read_users |
| user | read | `POST /api/v1/users` | backend/app/crud.py:35 | create_user -> get_user_by_email |
| user | read (only if user_in.email) | `PATCH /api/v1/users/me` | backend/app/crud.py:35 | update_user_me -> get_user_by_email |
| user | read | `POST /api/v1/users/signup` | backend/app/crud.py:35 | register_user -> get_user_by_email |
| user | read (only if user_in.email) | `PATCH /api/v1/users/{user_id}` | backend/app/crud.py:35 | update_user -> get_user_by_email |
