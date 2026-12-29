---
layer: data
generated_at: '2026-12-28T16:36:01Z'
engine_version: 0.1.0
confidence: high
sources:
- backend/app
---

# Personal data

2 columns look like they hold personal data and 1 holds credentials. Tags come from column names only: no data was read, and no values appear here. Each tag names the rule that fired so it can be checked; a tag comes from the name and is not a finding (confidence: medium).

## Personal data

| Store | Table | Column | Category | Why | Rule | Source |
|---|---|---|---|---|---|---|
| sqlalchemy (backend/app) | `user` | `email` | contact | email address | contact.email | backend/app/models.py:14 |
| sqlalchemy (backend/app) | `user` | `full_name` | name | a person's name | person.name | backend/app/models.py:17 |

By category: contact 1, name 1.

## Credentials

Not personal data, but must never be logged, exported or shown.

| Store | Table | Column | Why | Source |
|---|---|---|---|---|
| sqlalchemy (backend/app) | `user` | `hashed_password` | password or password hash | backend/app/models.py:53 |

## Possible secrets written in the code

No line in the code looked like a key or token written into it: a known key format, or a long generated-looking value given to a secret's name. Short words given as passwords (a script's default such as `secret`) are not listed, nor test files, CI files, fixtures, seeds and examples.

## How the rules work

- Names, contact details, login names, postal addresses, city-level location, payment card details, government IDs, dates of birth, IP addresses and IDs that follow one visitor are tagged.
- A bare `name` column is tagged only in a table about people (users, customers, buyers, ...).
- State, country and region are tagged only as part of a postal address.
- Flags about a field are not the field: `EmailConfirmed` is not an email address.
- Not tagged: surrogate and foreign keys, device attributes, and free-text and JSON columns whose name and table say nothing about what they hold (they may hold personal data at run time, but the schema cannot tell). Free-text and JSON columns are tagged when their name or table says they hold a message, a form's answers, a file's contents or a person's details.
