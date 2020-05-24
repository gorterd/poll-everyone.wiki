# Database Schema

## `users`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `username`        | string    | not null, indexed, unique      |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null, unique               |
| `session_token`   | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
