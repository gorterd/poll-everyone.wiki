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

## `polls`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null    |
| `type`           | string    | not null               |
| `image_url`           | string    | (bonus), optional              |
| `locked`           | boolean    | not null               |
| `activated`           | boolean    | not null               |
| `user_id`        | integer    | not null, indexed, foreign key      |
| `group_id`       | string    | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `answer_choices`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `body`           | string    | not null    |
| `correct`           | boolean    | optional              |
| `poll_id`        | integer    | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `responses`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `body`           | string    | not null, letter choice (or text, bonus)    |
| `respondent_id`           | integer    | not null, indexed, foreign key              |
| `answer_choice_id`        | integer    | not null, indexed, foreign key      |
| `run_id`        | integer    | (bonus), not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |