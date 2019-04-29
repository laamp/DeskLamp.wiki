## `users`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `email`          | string    | not null, unique, indexed |
| `name`           | string    | not null                  |
| `company_name`   | string    |                           |
| `job_title`      | string    |                           |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, unique, indexed |
| `avatar_url`     | string    |                           |
| `owner`          | bool      | not null, default false   |
| `timestamps`     | datetime  | not null                  |

## `organizations`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | primary key, not null     |
| `name`        | string    | not null, unique, indexed |
| `description` | text      |                           |
| `timestamps`  | datetime  | not null                  |

## `users_to_organizations` 
### Join table
| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| `id`                  | integer   | primary key, not null          |
| `user_id`             | integer   | foreign key, not null, indexed |
| `organization_id`     | integer   | foreign key, not null, indexed |
* `user_id` references `users` table
* `organization_id` references `organizations` table

## `hubs`
| column name       | data type | details                                    |
|-------------------|-----------|--------------------------------------------|
| `id`              | integer   | primary key, not null                      |
| `name`            | string    | not null                                   |
| `description`     | text      |                                            |
| `organization_id` | integer   | foreign key, not null, indexed             |
| `type`            | string    | not null, "company" or "team" or "project" |
| `timestamps`      | datetime  | not null                                   |
* `organization_id` references `organizations` table

## `message_boards`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | primary key, not null          |
| `hub_id`     | integer   | foreign key, not null, indexed |
* `hub_id` references `hubs` table

## `message_board_posts`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | primary key, not null          |
| `category`         | string    |                                |
| `title`            | string    | not null                       |
| `body`             | text      | not null                       |
| `author_id`        | integer   | foreign key, not null, indexed |
| `message_board_id` | integer   | foreign key, not null, indexed |
| `timestamps`       | datetime  | not null                       |
* `author_id` references `users` table
* `message_board_id` references `message_boards` table

## `todo_list_collections`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | primary key, not null          |
| `hub_id`     | integer   | foreign key, not null, indexed |
* `hub_id` references `hubs` table

## `todo_lists`
| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| `id`                 | integer   | primary key, not null          |
| `name`               | string    | not null                       |
| `details`            | text      |                                |
| `todo_collection_id` | integer   | foreign key, not null, indexed |
| `timestamps`         | datetime  | not null                       |
* `todo_collection_id` references `todo_list_collections` table

## `todo_tasks`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | primary key, not null          |
| `name`         | string    | not null                       |
| `done`         | boolean   | not null, default false        |
| `assignee_id`  | integer   | foreign key, not null, indexed |
| `author_id`    | integer   | foreign key, not null, indexed |
| `todo_list_id` | integer   | foreign key, not null, indexed |
| `due_date`     | date      | not null                       |
| `details`      | text      |                                |
| `timestamps`   | datetime  | not null                       |
* `todo_list_id` references `todo_lists` table
* `assignee_id` references `users` table
* `author_id` references `users` table

## `schedules`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | primary key, not null          |
| `hub_id`    | integer   | foreign key, not null, indexed |
* `hub_id` references `hubs` table

## `events`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | primary key, not null          |
| `author_id`   | integer   | foreign key, not null, indexed |
| `notes`       | text      | not null                       |
| `start_date`  | date      |                                |
| `end_date`    | date      |                                |
| `schedule_id` | integer   | foreign key, not null, indexed |
| `timestamps`  | datetime  | not null                       |
* `author_id` references `users` table
* `schedule_id` references `schedules` table
