# Database Table Schemas

### `users` Table

| Field             | Type      | Options | Description                     |
| -                 | -         | -       | -                               |
| id                | BIGINT    | PK, AI  | Incrementing identifier.        |
| email             | VARCHAR   |         | The e-mail a user logs in with. |
| email_verified_at | TIMESTAMP |         |                                 |
| password          | VARCHAR   |         | Hashed password.                |
