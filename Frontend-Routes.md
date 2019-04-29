# Frontend Routes

### App Components
* `Root`
  * `App`
    * `Navbar`
    * `DeskLamp` (main app component)

### Routes
* `/`
  * `SplashScreen`
* `/login`
  * `NewSessionForm`
* `/signup`
  * `NewSessionForm`
* `/org/:org_id`
  * `HubIndex`
    * `HubItem`
* `/hub/:hub_id`
  * `MessageBoard`
  * `TodoCollection`
  * `Schedule`
* `/message_board/:mb_id`
  * `MessageBoardIndex`
    * `MessageBoardPost`
* `/todo_lists/:todo_list_id`
  * `TodoListIndex`
    * `TodoList`
      * `TodoTask`
* `/schedule/:schedule_id`
  * `Calendar`
  * `EventIndex`
    * `Event`