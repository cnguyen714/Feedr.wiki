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
| `user_id`    | integer   | not null, indexed, foreign key  |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `name`
* index on `user_id`

## `sources`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed, unique   |
| `description` | string    |                       |
| `source_url`  | string    | not null              |
| `rss_url`     | string    | not null, indexed, unique      |
| `icon_url`    | string    |                       |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `name, unique: true`
* index on `feed_url, unique: true`

## `follows`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `feed_id`    | integer   | not null, foreign key, indexed |
| `source_id`  | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `feed_id`
* index on `source_id`
* index on `[feed_id, source_id], unique: true`

## `articles`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `title`     | string    | not null, indexed     |
| `body`      | string    | not null, indexed     |
| `article_url`| string    | not null, indexed, unique              |
| `image_url` | string    |                       |
| `source_id`   | integer   | not null, indexed, foreign key |
| `published_at` | integer | not null
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |
* index on `title`
* index on `body`
* index on `source_url, unique: true`
* index on `source_id`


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
