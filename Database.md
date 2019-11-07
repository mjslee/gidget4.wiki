# Database

## Common Fields (or Columns)
Unless specified, all tables will contain two `TIMESTAMP` columns, `created_at`
and `updated_at`.

All fields are `NOT NULL` by default.


| email             | VARCHAR   |         | The e-mail a user logs in with. |
| email_verified_at | TIMESTAMP |         |                                 |
| password          | VARCHAR   |         | Hashed password.                |
