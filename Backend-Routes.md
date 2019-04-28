# Backend Routes
## HTML
* `GET /` `static_pages#root`
## API Endpoints
### `users`
* `GET /api/users/:id` -- brings up a particular user's profile modal
* `POST /api/users` -- creates a new user (sign up)
### `session`
* `POST /api/session` -- create new session (log in)
* `DELETE /api/session` -- destroy current session (log out)
### `organizations`
* `POST /api/orgs` -- create new org for current user
* `PATCH /api/orgs/:user_id` -- adds a user to the current org
### `hubs`
* `GET /api/hubs` -- get all relevant hubs for the current user
* `GET /api/hubs/:id` -- takes current user to a specific hub's home page
* `POST /api/hubs` -- creates a new hub for the current user
* `PATCH /api/hubs/:id` -- updates a hub
* `DELETE /api/hubs/:id` -- removes a hub
### `message_board_posts`
### `todo_lists`
### `todo_tasks`
### `events`