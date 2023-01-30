# Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `questions`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key, unique  |
| `title`       | string    | not null, indexed              |
| `poster_id`   | bigint    | not null, indexed, foreign key |
| `body`        | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `answers`
| column name | data type | details                                |
|-------------|-----------|----------------------------------------|
| `id`          | bigint    | not null, indexed, primary key, unique |
| `poster_id`   | bigint    | not null, indexed, foreign key         |
| `question_id` | bigint    | not null, indexed, foreign key         |
| `body`        | text      | not null                               |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `votes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `voter_id`    | bigint    | not null, indexed, foreign key |
| `voted_id`   | bigint    | not null, indexed, foreign key |