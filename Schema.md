## `users`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `email`          | string    | not null, unique, indexed |
| `name`           | string    | not null                  |
| `company_name`   | string    |                           |
| `job_title`      | string    |                           |
| `password_digest`| string    | not null, unique          |
| `session_token`  | string    | not null, unique, indexed |
| `avatar_url`     | string    |                           |
| `owner`          | bool      | not null, default false   |
| `timestamps`     | datetime  | not null                  |
* `users` will belong to `organizations` through `users_to_orgs` table
* `users` have many `message_board_posts` from `author_id`

## `users_to_orgs`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `user_id`    | integer   | foreign key, not null |
| `org_id`     | integer   | foreign key, not null |

## `organizations`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | primary key, not null |
| `name`        | string    | not null, unique      |
| `description` | text      |                       |

## `hubs`
| column name   | data type | details                                    |
|---------------|-----------|--------------------------------------------|
| `id`          | integer   | primary key, not null                      |
| `name`        | string    | not null                                   |
| `description` | text      |                                            |
| `org_id`      | integer   | foreign key, not null                      |
| `type`        | string    | not null, "company" or "team" or "project" |
* `org_id` references `organizations` table

## `message_boards`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `hub_id`     | integer   | foreign key, not null |
* `hub_id` references `hubs` table

## `message_board_posts`
| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| `id`               | integer   | primary key, not null |
| `category`         | string    |                       |
| `title`            | string    | not null              |
| `body`             | text      | not null              |
author_id
| `message_board_id` | text      | not null              |
* `message_board_id` references `message_boards` table

## `todo_list_collections`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `hub_id`     | integer   | foreign key, not null |
* `hub_id` references `hubs` table

## `todo_lists`
| column name          | data type | details               |
|----------------------|-----------|-----------------------|
| `id`                 | integer   | primary key, not null |
| `name`               | string    | not null              |
| `details`            | text      |                       |
| `todo_collection_id` | integer   | foreign key, not null |
* `todo_collection_id` references `todo_list_collections` table

## `todo_tasks`
| column name    | data type | details                 |
|----------------|-----------|-------------------------|
| `id`           | integer   | primary key, not null   |
| `name`         | string    | not null                |
| `done`         | boolean   | not null, default false |
| `todo_list_id` | integer   | foreign key, not null   |
| `due_date`     | datetime  | not null                |
| `details`      | text      |                         |
* `todo_list_id` references `todo_lists` table

## `schedules`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | primary key, not null |
| `hub_id`    | integer   | foreign key, not null |
* `hub_id` references `hubs` table

## `events`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | primary key, not null |
| `author_id`       | integer   | foreign key, not null |
| `timestamp`       | datetime  | not null              |
| `notes`           | text      | not null              |
| `timeframe`       | string    |                       |
| `schedule_id`     | integer   | foreign key, not null |
* `author_id` references `users` table
* `schedule_id` references `schedules` table
