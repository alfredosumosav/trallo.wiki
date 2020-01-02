## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `boards`
| column name  | data type | details                            |
|--------------|-----------|------------------------------------|
| `id`         | integer   | not null, primary key              |
| `title`      | string    | not null, indexed                  |
| `author_id`  | integer   | not null, indexed, foreign key     |
| `created_at` | datetime  | not null                           |
| `updated_at` | datetime  | not null                           |
- index on `title`
- index on `author_id`
- `author_id` references `users`

## `lists`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null                       |
| `board_id`   | integer   | not null, indexed, foreign key |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
- index on `board_id`
- index on `author_id`
- `board_id` references `boards`
- `author_id` references `users`

## `cards`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null, indexed, unique      |
| `description` | text      |                                |
| `due_date`    | datetime  | not null                       |
| `board_id`    | integer   | not null, indexed, foreign key |
| `list_id`     | integer   | not null, indexed, foreign key |
| `author_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- index on `title, unique: true`
- index on `board_id`
- index on `list_id`
- index on `author_id`
- `board_id` references `boards`
- `list_id` references `lists`
- `author_id` references `users`

## `comments`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | text      | not null                       |
| `card_id`    | string    | not null, indexed, foreign key |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
- index on `card_id`
- index on `author_id`
- `card_id` references `cards`
- `author_id` references `users`

## `board_memberships`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `member_id`  | integer   | not null, indexed, foreign key |
| `board_id`   | integer   | not null, indexed, foreign key |
| `admin`      | boolean   | not null, default: false       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
- index on `member_id`
- index on `board_id`
- `member_id` references `users`
- `board_id` references `boards`

## `card_memberships`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `member_id`  | integer   | not null, indexed, foreign key |
| `card_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
- index on `member_id`
- index on `card_id`
- `member_id` references `users`
- `card_id` references `cards`