# Database Schema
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
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `feeds`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `feed_url`   | string    | not null              |
| `source_id`  | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `name`
* index on `source_id`

## `sources`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed, unique   |
| `source_url`         | string    | not null              |
| `logo_url`    | string    |                       |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `name, unique: true`


## `articles`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `title`     | string    | not null, indexed     |
| `body`      | string    | not null, indexed     |
| `article_url`       | string    | not null              |
| `image_url` | string    |                       |
| `feed_id`   | integer   | not null, foreign_key |
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |
* index on `title`
* index on `body`
* index on `feed_id`


## `reads`
| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| `id`        | integer   | not null, primary key         |
| `user_id`   | integer   | not null, foreign key         |
| `article_id`| integer   | not null, foreign key         |
| `created_at`| datetime  | not null                      |
| `updated_at`| datetime  | not null                      |
* index on `[article_id, user_id], unique: true`
* index on `user_id`
* index on `article_id`
