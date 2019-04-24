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

## `messages`
| column name  | data type | details                      |
|--------------|-----------|------------------------------|
| `id`         | integer   | primary key, not null        |
| `user_id`    | integer   | foreign key, not null, index |
| `body`       | text      | not null                     |
| `timestamps` | datetime  | not null                     |
* `user_id` references `users` table