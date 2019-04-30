# Frontend Routes

### App Components
* Root
  * App
    * Navbar
    * DeskLamp (main app component)

### Routes
* `/`
  * SplashScreen
* `/login`
  * NewSessionForm
* `/signup`
  * NewSessionForm
* `/org/:id`
  * HubIndex
    * HubItem
* `/hub/:hub_id`
  * MessageBoard
  * TodoCollection
  * Schedule
* `/message_board/:id`
  * MessageBoardIndex
    * MessageBoardPost
* `/todo_lists/:id`
  * TodoListIndex
    * TodoList
      * TodoTask
* `/schedule/:id`
  * Calendar
  * EventIndex
    * Event