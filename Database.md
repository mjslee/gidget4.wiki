# Database

## Common Fields (or Columns)
Unless specified, all tables will contain two `TIMESTAMP` columns, `created_at`
and `updated_at`.

All fields are `NOT NULL` by default.


# Tables

## Table: `users`

### Description
`users` table contains all basic user account requirements.\
Personal data belongs in the `user_profiles` table with a reference to `users.id`.

### Schema
| Field             | Type           | Options | Description                     |
| -                 | -              | -       | -                               |
| id                | `BIGINT`       | PK, AI  | Incrementing identifier.        |
| email             | `VARCHAR`      |         | The e-mail a user logs in with. |
| email_verified_at | `TIMESTAMP`    |         |                                 |
| password          | `VARCHAR`      |         | Hashed password.                |
| remember_token    | `VARCHAR(100)` |         | Login rememberance token.       |
| last_ip_address   | `VARCHAR`      |         | Last IP address logged in with. |
| last_user_agent   | `VARCHAR`      |         | Last user-agent logged in with. |

### Example User Row
```yaml
{
  id: 1,
  email: 'john@smith.com',
  email_verified_at: '2020-01-01 00:00:00',
  password: '$2y$12$g6bkbImLrKgNArKUsHR2w.08DG3sGL06DskYMWa88ZMIIpchbdAEa',
  remember_token: 'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX',
  last_ip_address: '91.84.23.144',
  last_user_agent: 'Mozilla/5.0 (X11; Linux x86_64; rv:70.0) Gecko/20100101 Firefox/70.0'
}
```


## Table: `user_profiles`

### Description
`user_profiles` is a complementary table for the `users` table's rows.\
Each editable field should be NULLABLE as to be optional for users to specify.

`name`, `gender`, `has_coding_experience` fields are of `VARCHAR` type for more
flexibility and more options in the future.
The `birthday` field is of the `TIMESTAMP` data type for the same reason.

### Schema
| Field             | Type        | Options    | Description                  |
| -                 | -           | -          | -                            |
| id                | `BIGINT`    | PK, AI     | Incrementing identifier.     |
| user_id           | `BIGINT`    | FK, UNIQUE | References `users.id`.       |
| name              | `VARCHAR`   | NULLABLE   | Name of user.                |
| gender            | `VARCHAR`   | NULLABLE   | Gender of user.              |
| coding_experience | `VARCHAR`   | NULLABLE   | Coding experience of user.   |
| birthday          | `TIMESTAMP` | NULLABLE   | Only year is needed for now. |


### Example User Profile Row
```yaml
{
  id: 1,
  user_id: 1,
  name: 'John Smith',
  gender: 'Other',
  coding_experience: 'Novice',
  birthday: '2020-01-01 00:00:00'
}
```


## Table: `levels`

### Description
The `levels` table contains official and user-created levels.

### Schema
| Field         | Type          | Options      | Default | Description                                   |
| -             | -             | -            | -       | -                                             |
| id            | `BIGINT`      | PK, AI       |         | Incrementing identifier.                      |
| user_id       | `BIGINT`      | FK, NULLABLE |         | References `users.id`.                        |
| name          | `VARCHAR`     |              |         | Name of level.                                |
| description   | `TEXT`        |              |         | Description of level.                         |
| type          | `VARCHAR(16)` |              |         | Type of level. (`norm`, `exam`, ...)          |
| level         | `JSON`        |              |         | Level JSON object.                            |
| solution_code | `TEXT`        |              |         | Solution code for level.                      |
| difficulty    | `VARCHAR(16)` |              | `''`    | Level difficulty. For internal use.           |
| published     | `BOOLEAN`     |              | `false` | Public availability of level.                 |
| official      | `BOOLEAN`     |              | `false` | Official level is editable by administrators. |


### Example Level Row
```yaml
{
  id: 1,
  user_id: 1,
  name: 'My First Level',
  description: 'This is my very first level.',
  type: 'normal',
  published: false,
  level: {
    code: 'left()',
    size: 3
    ...
  },
  solution_code: 'right()',
  difficulty: 'Easy'
}
```



## Table: `level_sets`

### Description
The `level_sets` table contains a set of levels to be used as a curriculum.

### Schema
| Field       | Type          | Options      | Default | Description                                   |
| -           | -             | -            | -       | -                                             |
| id          | `BIGINT`      | PK, AI       |         | Incrementing identifier.                      |
| user_id     | `BIGINT`      | FK, NULLABLE |         | References `users.id`.                        |
| name        | `VARCHAR`     |              |         | Name of level set.                            |
| description | `TEXT`        |              |         | Description of level set.                     |
| difficulty  | `VARCHAR(16)` |              | `''`    | Level set difficulty. For internal use.       |
| published   | `BOOLEAN`     |              |         | Public availability of level set.             |
| official    | `BOOLEAN`     |              | `false` | Official level is editable by administrators. |

### Example Level Set Row
```yaml
{
  id: 1,
  user_id: 1,
  name: 'My First Level Set',
  description: 'This is my very first level set.',
  published: false
}
```


## Table: `level_progress`

### Description
The `progress` table contains progress of a user's level completion.

### Schema
| Field             | Type        | Options      | Description                              |
| -                 | -           | -            | -                                        |
| id                | `BIGINT`    | PK, AI       | Incrementing identifier.                 |
| string_id         | `VARCHAR`   | NULLABLE     | Random string for guest players.         |
| user_id           | `BIGINT`    | FK, NULLABLE | References `users.id`.                   |
| level_id          | `BIGINT`    | FK, NULLABLE | References `levels.id`.                  |
| load_count        | `INT`       |              | Count of times level was loaded.         |
| tooltip_count     | `INT`       |              | Count of times tooltips were displayed.  |
| restore_count     | `INT`       |              | Amount of times restore button was used. |
| reset_count       | `INT`       |              | Amount of times reset button was used.   |
| play_duration     | `BIGINT`    |              | Duration of total play time.             |
| doc_duration      | `BIGINT`    |              | Duration of documentation focus.         |
| focus_duration    | `BIGINT`    |              | Duration of game focus.                  |
| idle_duration     | `BIGINT`    |              | Duration of unfocused idle time.         |
| tutorial_duration | `BIGINT`    |              | Duration of tutorial focus.              |
| completed_at      | `TIMESTAMP` | NULLABLE     | Timestamp of level completion.           |

### Example Level Set Row
```yaml
{
  id: 1,
  user_id: 1,
  level_id: 1,
  load_count: 5,
  tooltip_count: 5,
  restore_count: 3,
  reset_count: 0,
  play_duration: 300,
  doc_duration: 90,
  focus_duration: 240,
  idle_duration: 60,
  tutorial_duration: 30,
  completed_at: null,                  // Incomplete
  completed_at: '2020-01-01 00:00:00'  // Complete
}
```


## Table: `code`

### Description
The `code` table contains user evaluated code and details about evaluation.

### Schema
| Field                  | Type      | Options      | Description                               |
| -                      | -         | -            | -                                         |
| id                     | `BIGINT`  | PK, AI       | Incrementing identifier.                  |
| user_id                | `BIGINT`  | FK, NULLABLE | References `users.id`.                    |
| level_id               | `BIGINT`  | FK, NULLABLE | References `levels.id`.                   |
| code                   | `TEXT`    |              | Initial level code.                       |
| code_hash              | `VARCHAR` |              | Hashed code value.                        |
| step_count             | `INT`     |              | Count of eval steps.                      |
| evaluation_count       | `INT`     |              | Count of times identical code was evaled. |
| evaluation_duration_ms | `BIGINT`  |              | Milliseconds taken to execute.            |
| ip_address             | `VARCHAR` |              | User IP address.                          |
| user_agent             | `VARCHAR` |              | Browser user-agent.                       |

### Example Code Row
```yaml
{
  id: 1,
  user_id: 1,
  level_id: 1,
  code: 'left()',
  code_hash: 'c2ba84a007c10beaf9474970847e0e13',
  step_count: 1,
  evaluation_count: 4,
  evaluation_duration_ms: 100,
  ip_address: '91.84.23.144',
  user_agent: 'Mozilla/5.0 (X11; Linux x86_64; rv:70.0) Gecko/20100101 Firefox/70.0'
}
```


## (Unfinished) Table: `events`

### Description

### Schema
| Field    | Type     | Options      | Description              |
| -        | -        | -            | -                        |
| id       | `BIGINT` | PK, AI       | Incrementing identifier. |
| user_id  | `BIGINT` | FK, NULLABLE | References `users.id`.   |
| level_id | `BIGINT` | FK, NULLABLE | References `levels.id`.  |


# Junction Tables

## Table: `level_level_set`

### Description
Table `level_sets` can own many `levels`.

### Schema
| Field        | Type     | Options | Description                          |
| -            | -        | -       | -                                    |
| id           | `BIGINT` | PK, AI  | Incrementing identifier.             |
| level_set_id | `BIGINT` | FK      | References `level_sets.id`.          |
| level_id     | `BIGINT` | FK      | References `levels.id`.              |
| position     | `INT`    |         | The level's position in a level set. |
