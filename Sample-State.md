# Sample State

```
{
  entities: {
    organizations: {
      1: {
        id: 1,
        name: "Twitter",
        description: "App to communicate all over the world"
      },
      2: {
        id: 12,
        name: "Cash App",
        description: "Easily transfer cash to your friends"
      }
    },
    hubs: {
      11: {
        id: 11,
        name: "Square Cash Live Ops",
        description: "Customer service dev team",
        orgId: 12,
        type: "team"
      },
      23: {
        id: 23,
        name: "Twitter Main Hub",
        description: "Company-wide Twitter Hub",
        orgId: 1,
        type: "company"
      },
    },
    users: {
      1011: {
        id: 1011,
        email: "steven@twitter.com",
        name: "Steven Smith",
        companyName: "twitter",
        jobTitle: "Engineer II",
        avatarUrl: "/imgs/stevenS.png",
        createdAt: "Apr 11, 2016"
      },
      234: {
        id: 234,
        email: "stacy.t@gmail.com",
        name: "Stacy Tracy",
        companyName: "Cash App",
        jobTitle: "Product Manager",
        avatarUrl: "/avatar/default_1.jpg",
        createdAt: "Jun 13, 2018"
      }
    },
    todoListCollections: {
      1: {
        id: 1,
        hubId: 300
      }
    },
    todoLists: {
      2: {
        id: 2,
        name: "Priority Tasks",
        details: "P0 tasks",
        todoCollectionId: 1
      }
    },
    todoListTasks: {
      1: {
        id: 1,
        name: "Login screen",
        done: false,
        details: "Fix login screen issue",
        todoListId: 2,
        dueDate: "Dec 20, 2019"
      }
    },
    schedules: {
      1: {
        id: 1,
        hubId: 110
      }
    },
    events: {
      1: {
        id: 1,
        authorId: 1,
        timestamp: "some date",
        note: "Christmas Eve",
        timeframe: "All day",
        scheduleId: 1,
        usersEventsId: 2
      }
    },
    ui: {
      loading: true / false
    },
    errors: {
      login: [
        "Incorrect username/password combination"
      ]
    },
    session: {
      currentUser: 1011,
      currentOrg: 2
    }
  }
}
```