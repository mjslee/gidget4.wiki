## Parameter and Response Types
Parameters types are as follows, unless otherwise specified.
| Key            | Type        | Example Value                                                |
| -              | -           | -                                                            |
| `id`           | Integer     | `1`                                                          |
| `email`        | String      | john@smith.com                                               |
| `name`         | String      | John Smith                                                   |
| `gender`       | String      | Other                                                        |
| `message`      | String      | Welcome!                                                     |
| `birthdate`    | Date String | `2000-01-01`                                                 |
| `level`        | JSON String | `{ name: 'Level 1', description: 'Complete level 1!', ... }` |
| `levels`       | JSON String | `{ levels: [1, 2, 3]  }`                                     |
| `solutionCode` | JSON String | `{ name: 'Level 1', description: 'Complete level 1!', ... }` |
| `isPublished`  | Boolean     | `false`                                                      |

## Auth Endpoints
| Description       | Method | URL             | Role  | Parameters                  | Response   |
| -                 | -      | -               | -     | -                           | -          |
| User registration | POST   | `/api/register` | Guest | `email`, `name`, `password` |            |
| User login        | POST   | `/api/login`    | Guest | `email`, `password`         |            |
| Get user          | GET    | `/api/user`     | User  |                             | `{ user }` |

## User Endpoints
| Description           | Method | URL         | Role | Parameters            | Response      |
| -                     | -      | -           | -    | -                     | -             |
| Update user profile   | PATCH  | `/api/user` | User | `gender`, `birthdate` | `{ message }` |
| Add coding experience | POST   | `/api/user` | User | `codingExperience`    | `{ message }` |

## Levels Endpoints
| Description      | Method | URL             | Role | Parameters                                     | Response |
| -                | -      | -               | -    | -                                              | -        |
| Add level        | POST   | `/api/level`    | User | `name`, `solutionCode`, `level`, `isPublished` | `{ id }` |
| Update level     | PATCH  | `/api/level/id` | User | `name`, `solutionCode`, `level`, `isPublished` |          |
| Delete level     | DELETE | `/api/level/id` | User |                                                |          |
| Add level set    | POST   | `/api/set`      | User | `name`, `levels`, `isPublished`                | `{ id }` |
| Update level set | PATCH  | `/api/set/id`   | User | `name`, `levels`, `isPublished`                |          |
| Delete level set | DELETE | `/api/set/id`   | User |                                                |          |
