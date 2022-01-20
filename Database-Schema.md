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
| `public`      | boolean   | not null                     |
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
| `sender_id`   | integer   | foreign key, index, not null |
| `body`        | text      | not null                     |
| `channel id`  | integer   | foreign key, index, not null |
| `created at`  | datetime  | not null                     |
| `updated_at`  | datetime  | not null                     |

* `sender_id` and `receiver_id` reference the `users` table and are indexed
* `channel_id` references the channel table
* `convo_type` will either be a direct/private message or a channel message

## `direct_messages`

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `user_id`    | integer   | not null, indexed     |
| `friend_id`  | integer   | not null, indexed     |
| `body`       | text      | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* `user_id` references `users` table
* `friend_id` references `users` table
* `user_id` and `friend_id` are both indexed

## `friends`

| Column Name  | Data Type | Details                      |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `user1_id`   | integer   | foreign key, index, not null |
| `user2_id `  | integer   | foreign key, index, not null |
| `created_at` | datetime  | not null                     |
| `updated_at` | datetime  | not null                     |

* `user1_id` and `user2_id` both reference the `users` table and are both indexed

## `server_memberships`

| Column Name  | Data Type | Details                      |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `user_id`    | integer   | foreign key, index, not null |
| `server_id`  | integer   | foreign key, index, not null |
| `created_at` | datetime  | not null                     |
| `updated_at` | datetime  | not null                     |

* `user_id` and `server_id` are both indexed and foreign keys
* `user_id` references the `users` table
* `server_id` references the `servers` table

## `dm_memberships`

| Column Name  | Data Type | Details                      |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `user_id`    | integer   | foreign key, index, not null |
| `dm_id`      | integer   | foreign key, index, not null |
| `created_at` | datetime  | not null                     |
| `updated_at` | datetime  | not null                     |

* `user_id` and `dm_id` are both indexed and foreign keys
* `user_id` references the `users` table
* `dm_id` references the `direct_messages` table

