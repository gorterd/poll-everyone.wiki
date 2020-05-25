# Database Schema

## `users`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `username`        | string    | not null, indexed, unique      |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null, unique               |
| `session_token`   | string    | not null, indexed, unique      |
| `response_url`           | string    | not null, unique    |
| `activatable_id`        | integer    | optional, indexed, foreign key       |
| `activatable_type`        | string    | optional     |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `response_url` is the url from which participants can respond to a user's active poll / survey
* `activatable` represents a polymorphic belongs_to association with the user's active poll / survey

## `polls`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null    |
| `type`           | string    | not null               |
| `locked`           | boolean    | not null               |
| `user_id`        | integer    | not null, indexed, foreign key      |
| `group_id`       | integer    | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
| `image_url`           | string    | (bonus), optional              |
| `survey_id`       | integer    | (bonus), optional, indexed, foreign key      |
| `current_run_id`       | integer    | (bonus), optional, indexed, foreign key      |
* `current_run_id` points to the run that responses to a poll at any given moment should belong to
* type: the type of poll, such as word choice, open-ended, or clickable image 

## `answer_options`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `key`           | string    | not null    |
| `type`          | string | not null |
| `body`           | string    | not null    |
| `correct`           | boolean    | optional              |
| `poll_id`        | integer    | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `key` is the letter of the option, so we have consistent ordering 
* `type` could be multiple-choice option, clickable region


## `responses`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `respondent_id`           | integer    | not null, indexed, foreign key              |
| `answer_option_id`        | integer    | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
| `body`           | string    | (bonus), optional    |
| `run_id`        | integer    | (bonus), not null, indexed, foreign key      |

## `runs` (bonus)
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null    |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `reports` (bonus)