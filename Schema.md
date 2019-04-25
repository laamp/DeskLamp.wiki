## `users`
| column name      | data type | details                 |
|------------------|-----------|-------------------------|
| `id`             | integer   | primary key, not null   |
| `email`          | string    | not null, unique        |
| `name`           | string    | not null                |
| `company_name`   | string    |                         |
| `job_title`      | string    |                         |
| `password_digest`| string    | not null, unique        |
| `session_token`  | string    | not null, unique        |
| `avatar_url`     | string    |                         |
| `owner`          | bool      | not null, default false |
| `timestamps`     | datetime  | not null                |

## `users_to_orgs`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `user_id`    | integer   | foreign key, not null |
| `org_id`     | integer   | foreign key, not null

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

## `chats`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `hub_id`     | integer   | foreign key, not null |
* `hub_id` references `hubs` table

## `messages`
| column name  | data type | details                      |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `user_id`    | integer   | foreign key, not null, index |
| `chat_id`    | integer   | foreign key, not null, index |
| `body`       | text      | not null                     |
| `timestamps` | datetime  | not null                     |
* `user_id` references `users` table
* `chat_id` references `chats` table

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
| `message_board_id` | text      | not null              |
* `message_board_id` references `message_boards` table

## `mb_post_comments`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `author_id`  | integer   | foreign key, not null |
| `timestamp`  | datetime  | not null              |
| `body`       | text      | not null              |
| `mb_post_id` | integer   | foreign key, not null |
* `mb_post_id` references `message_board_posts` table
* `author_id` references `users` table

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

## `todo_task_comments`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | primary key, not null |
| `author_id`    | integer   | foreign key, not null |
| `timestamp`    | datetime  | not null              |
| `body`         | text      | not null              |
| `todo_task_id` | integer   | foreign key, not null |
* `todo_task_id` references `todo_tasks` table
* `author_id` references `users` table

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
| `users_events_id` | integer   | foreign key           |
* `author_id` references `users` table
* `schedule_id` references `schedules` table
* `users_events_id` references `users_events` table

## `users_events`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | primary key, not null |
| `user_id`   | integer   | foreign key, not null |
| `event_id`  | integer   | foreign key, not null |
* `user_id` references `users` table
* `event_id` references `events` table

## `docs_and_files`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | primary key, not null |
| `hub_id`    | integer   | foreign key, not null |
* `hub_id` references `hubs` table

## `docs`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | primary key, not null |
| `author_id` | integer   | foreign key, not null |
| `title`     | string    | not null              |
| `body`      | text      | not null              |
| `timestamp` | datetime  | not null              |
| `file`      | data      |                       |
* `author_id` references `users` table
