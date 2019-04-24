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
| `company id`  | integer   | foreign key, not null                      |
| `type`        | string    | not null, "company" || "team" || "project" |
* `company_id` references `companies` table

## `chats`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `company_id` | integer   | foreign key, not null |
* `company_id` references `companies` table

## `message_board`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `company_id` | integer   | foreign key, not null |
* `company_id` references `companies` table

## `todo_list_collection`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | primary key, not null |
| `company_id` | integer   | foreign key, not null |
* `company_id` references `companies` table

## `todos_list`
| column name          | data type | details               |
|----------------------|-----------|-----------------------|
| `id`                 | integer   | primary key, not null |
| `name`               | string    | not null              |
| `details`            | text      |                       |
| `todo_collection_id` | integer   | foreign key, not null |
* `FIX THIS` references `companies` table

## `todo_task`
| column name    | data type | details                 |
|----------------|-----------|-------------------------|
| `id`           | integer   | primary key, not null   |
| `name`         | string    | not null                |
| `done`         | boolean   | not null, default false |
| `todo_list_id` | integer   | foreign key, not null   |
| `due_date`     | datetime  | not null                |
| `details`      | text      |                         |
* `todo_list_id` references `todo_list_table`

## `messages`
| column name  | data type | details                      |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `user_id`    | integer   | foreign key, not null, index |
| `body`       | text      | not null                     |
| `timestamps` | datetime  | not null                     |
* `user_id` references `users` table