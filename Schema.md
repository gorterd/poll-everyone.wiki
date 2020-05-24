# Database Schema

## `users`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `username`        | string    | not null, indexed, unique      |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null, unique               |
| `session_token`   | string    | not null, indexed, unique      |
| `response_url`           | string    | not null    |
| `activatable_id`        | integer    | optional, indexed, foreign key, polymorphic?       |
| `activatable_type`        | integer    | optional, polymorphic     |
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
| `user_id`        | integer    | not null, indexed, foreign key      |
| `group_id`       | integer    | not null, indexed, foreign key      |
| `survey_id`       | integer    | (bonus), optional, indexed, foreign key      |
| `current_run_id`       | integer    | (bonus), optional, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `answer_options`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `letter`           | string    | not null    |
| `body`           | string    | not null    |
| `correct`           | boolean    | optional              |
| `poll_id`        | integer    | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `responses`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `body`           | string    | (bonus), optional    |
| `respondent_id`           | integer    | not null, indexed, foreign key              |
| `answer_option_id`        | integer    | not null, indexed, foreign key      |
| `run_id`        | integer    | (bonus), not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |


## `runs` (bonus)
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null, letter choice (or text, bonus)    |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `reports` (bonus)