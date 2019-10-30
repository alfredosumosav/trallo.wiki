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
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `title`      | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
- index on `title`

## `lists`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `title`      | string    | not null              |
| `board_id`   | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## `cards`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `title`       | string    | not null, indexed, unique |
| `description` | text      |                           |
| `due_date`    | datetime  | not null                  |
| `list_id`     | integer   | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |
- index on `title, unique: true`

## `comments`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `body`       | text      | not null              |
| `card_id`    | string    | not null              |
| `author_id`  | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## `board_memberships`
| column name  | data type | details                  |
|--------------|-----------|--------------------------|
| `id`         | integer   | not null, primary key    |
| `member_id`  | integer   | not null, indexed        |
| `board_id`   | integer   | not null, indexed        |
| `admin`      | boolean   | not null, default: false |
| `created_at` | datetime  | not null                 |
| `updated_at` | datetime  | not null                 |
- index on `member_id`
- index on `board_id`

## `card_memberships`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `member_id`  | integer   | not null, indexed     |
| `card_id`    | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
- index on `member_id`
- index on `card_id`