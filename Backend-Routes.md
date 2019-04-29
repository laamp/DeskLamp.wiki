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
* `POST /api/organizations` -- create new org for current user
### `users_to_organizations`
* `POST /api/users_to_organizations` -- adds a user to the current org
### `hubs`
* `GET /api/hubs` -- get all relevant hubs for the current user
* `GET /api/hubs/:id` -- takes current user to a specific hub's home page
* `POST /api/hubs` -- creates a new hub for the current user
* `PATCH /api/hubs/:id` -- updates a hub
* `DELETE /api/hubs/:id` -- removes a hub
### `message_board_posts`
* `GET /api/message_board_posts` -- index view for message board
* `GET /api/message_board_posts/:message_board_post_id` -- show a specific message board post
* `POST /api/message_board_posts` -- create new post on the message board
* `PATCH /api/message_board_posts/:message_board_post_id` -- update post on the message board
* `DELETE /api/message_board_posts/:message_board_post_id` -- remove post from the message board
### `todo_lists`
* `GET /api/todo_lists` -- index view for todo lists
* `GET /api/todo_lists/:todo_list_id` -- show view for a specific todo list
* `POST /api/todo_lists` -- create new todo list
* `PATCH /api/todo_lists/:todo_list_id` -- update a todo list
* `DELETE /api/todo_lists/:todo_list_id` -- delete a todo list
### `todo_tasks`
* `GET /api/todo_tasks` -- index view for all tasks within a todo list
* `GET /api/todo_tasks/:task_id` -- show view for a specific task with a todo list
* `POST /api/todo_lists/:todo_list_id/todo_tasks` -- create new task inside a todo list
* `PATCH /api/todo_tasks/:task_id` -- update task on a todo list
* `DELETE /api/todo_tasks/:task_id` -- delete task from a todo list
### `events`
* `GET /api/events` -- index view for all events within a schedule
* `GET /api/events/:event_id` -- show view for a specific event within the schedule
* `POST /api/events` -- create new event inside the schedule
* `PATCH /api/events/:event_id` -- update event on the schedule
* `DELETE /api/events/:event_id` -- delete an event from the schedule



