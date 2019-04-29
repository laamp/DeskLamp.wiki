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
* `users` belong to `organizations` through `users_to_orgs` table
* `users` have many `message_board_posts` from `author_id`
* `users` have many `events`
* `usser` have many `todo_tasks`

## `organizations`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | primary key, not null     |
| `name`        | string    | not null, unique, indexed |
| `description` | text      |                           |
* `organizations` have many `users` through `users_to_orgs` table
* `organizations` have many `hubs`

## `users_to_orgs`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | primary key, not null          |
| `user_id`    | integer   | foreign key, not null, indexed |
| `org_id`     | integer   | foreign key, not null, indexed |
* joins table for `users` and `organizations`
* `user_id` references `users` table
* `org_id` references `organizations` table

## `hubs`
| column name   | data type | details                                    |
|---------------|-----------|--------------------------------------------|
| `id`          | integer   | primary key, not null                      |
| `name`        | string    | not null                                   |
| `description` | text      |                                            |
| `org_id`      | integer   | foreign key, not null, indexed             |
| `type`        | string    | not null, "company" or "team" or "project" |
* `org_id` references `organizations` table
* `hubs` belong to `organizations`
* `hubs` have one `message_boards`
* `hubs` have one `todo_list_collections`
* `hubs` have one `schedules`

## `message_boards`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | primary key, not null          |
| `hub_id`     | integer   | foreign key, not null, indexed |
* `hub_id` references `hubs` table
* `message_boards` belong to `hubs`
* `message_boards` have many `message_board_posts`

## `message_board_posts`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | primary key, not null          |
| `category`         | string    |                                |
| `title`            | string    | not null                       |
| `body`             | text      | not null                       |
| `author_id`        | integer   | foreign key, not null, indexed |
| `message_board_id` | integer   | foreign key, not null, indexed |
* `author_id` references `users` table
* `message_board_id` references `message_boards` table
* `message_board_posts` belong to `message_boards`
* `message_board_posts` belong to `users`

## `todo_list_collections`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | primary key, not null          |
| `hub_id`     | integer   | foreign key, not null, indexed |
* `hub_id` references `hubs` table
* `todo_list_collections` belong to `hubs`
* `todo_list_collections` have many `todo_lists`

## `todo_lists`
| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| `id`                 | integer   | primary key, not null          |
| `name`               | string    | not null                       |
| `details`            | text      |                                |
| `todo_collection_id` | integer   | foreign key, not null, indexed |
* `todo_collection_id` references `todo_list_collections` table
* `todo_lists` belong to `todo_list_collections`
* `todo_lists` have many `todo_tasks`

## `todo_tasks`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | primary key, not null          |
| `name`         | string    | not null                       |
| `done`         | boolean   | not null, default false        |
| `assignee_id`  | integer   | foreign key, not null, indexed |
| `author_id`    | integer   | foreign key, not null, indexed |
| `todo_list_id` | integer   | foreign key, not null, indexed |
| `due_date`     | datetime  | not null                       |
| `details`      | text      |                                |
* `todo_list_id` references `todo_lists` table
* `assignee_id` references `users` table
* `author_id` references `users` table
* `todo_tasks` belong to `todo_lists` and `users`

## `schedules`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | primary key, not null          |
| `hub_id`    | integer   | foreign key, not null, indexed |
* `hub_id` references `hubs` table
* `schedules` belong to `hubs`

## `events`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | primary key, not null          |
| `author_id`       | integer   | foreign key, not null, indexed |
| `timestamp`       | datetime  | not null                       |
| `notes`           | text      | not null                       |
| `timeframe`       | string    |                                |
| `schedule_id`     | integer   | foreign key, not null, indexed |
* `author_id` references `users` table
* `schedule_id` references `schedules` table
* `events` belong to `schedules`
* `events` belong to `users`
