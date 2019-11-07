# Database

## Common Fields (or Columns)
Unless specified, all tables will contain two `TIMESTAMP` columns, `created_at`
and `updated_at`.

All fields are `NOT NULL` by default.


# Tables

## `users` Table

### Description
`users` table contains all basic user account requirements.\
Personal data belongs in the `user_profiles` table with a reference to `users.id`.

### Schema
| Field             | Type           | Options | Description                     |
| -                 | -              | -       | -                               |
| id                | `BIGINT`       | PK, AI  | Incrementing identifier.        |
| email             | `VARCHAR(255)` |         | The e-mail a user logs in with. |
| email_verified_at | `TIMESTAMP`    |         |                                 |
| password          | `VARCHAR(255)` |         | Hashed password.                |
| remember_token    | `VARCHAR(100)` |         | Login rememberance token.       |
