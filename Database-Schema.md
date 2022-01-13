## `users`

| Column Name       | Data Type | Details                 |
|-------------------|-----------|-------------------------|
| `id`              | integer   | primary key, not null   |
| `username`        | string    | unique, index, not null |
| `email`           | string    | unique, not null        |
| `password_digest` | string    | not null                |
| `session_token`   | string    | unique, index, not null |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |

* `username` and `session_token` are both indexed
* `username`, `email`, and `session_token` must all be unique

## `servers`

| `Column Name` | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `owner_id`    | integer   | foreign key, index, not null |
| `name`        | string    | not null, index              |
| `created_at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

* `owner_id` references the `users` table
* `owner_id` and `name` are both indexed 

## `channels`

| Column Name  | Data Type | Details                      |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `name`       | string    | not null                     |
| `server_id`  | integer   | foreign key, index, not null |
| `created_at` | datetime  | not null                     |
| `updated_at` | datetime  | not null                     |

* `server_id` references the `servers` table and is indexed

## `messages`

| Column Name   | Data Type | Details                      |
|---------------|-----------|------------------------------|
| `id`          | integer   | primary key, not null        |
| `user_id`     | integer   | foreign key, index, not null |
| `body`        | text      | not null                     |
| `messageable` | references| polymorphic.                 |
| `created at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

* `user_id` references the `users` table and is indexed
* `messageable` references the `channel` or `conversations` tables
* `convo_type` will either be a direct/private message or a channel message

## `conversations`

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `name`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## `friends`

| Column Name  | Data Type | Details                      |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `user1_id`   | integer   | foreign key, index, not null |
| `user2_id `  | integer   | foreign key, index, not null |
| `created_at` | datetime  | not null                     |
| `updated_at` | datetime  | not null                     |

* `user1_id` and `user2_id` both reference the `users` table and are both indexed

