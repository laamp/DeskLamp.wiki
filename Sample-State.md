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
        org_id: 12,
        type: "team"
      },
      23: {
        id: 23,
        name: "Twitter Main Hub",
        description: "Company-wide Twitter Hub",
        org_id: 1,
        type: "company"
      },
    },
    users: {
      1011: {
        id: 1011,
        email: "steven@twitter.com",
        name: "Steven Smith",
        company_name: "twitter",
        job_title: "Engineer II",
        password_digest: "fwef23Fk9VKCkwpf39",
        session_token: "fjq384hp2fnq93pq",
        avatar_url: "/imgs/stevenS.png",
        created_at: "Apr 11, 2016"
      },
      234: {
        id: 234,
        email: "stacy.t@gmail.com",
        name: "Stacy Tracy",
        company_name: "Cash App",
        job_title: "Product Manager",
        password_digest: "fj34fh98njf984493",
        session_token: "Jtj348jBF203jfjf",
        avatar_url: "/avatar/default_1.jpg",
        created_at: "Jun 13, 2018"
      }
    },
    chats: {
      230: {
        id: 230,
        hub_id: 21,
      },
      728: {
        id: 728,
        hub_id: 9,
      }
    },
    messages: {
      10002: {
        id: 10002,
        user_id: 443,
        chat_id: 32,
        body: "Hello. Good morning! :wave:",
        created_at: "Oct 2, 2019"
      },
      568: {
        id: 568,
        user_id: 89,
        chat_id: 2073,
        body: ":party-parrot:",
        created_at: "Nov 3, 2017"
      },
    },
    todo_list_collections: {
      1: {
        id: 1,
        hub_id: 300
      }
    },
    todo_lists: {
      2: {
        id: 2,
        name: "Priority Tasks",
        details: "P0 tasks",
        todo_collection_id: 1
      }
    },
    todo_list_tasks: {
      1: {
        id: 1,
        name: "Login screen",
        done: false,
        details: "Fix login screen issue",
        todo_list_id: 2,
        due_date: "Dec 20, 2019"
      }
    },
    ui: {
      loading: true / false
    },
    schedules: {
      1: {
        id: 1,
        hub_id: 110
      }
    },
    events: {
      1: {
        id: 1,
        author_id: 1,
        timestamp: "some date",
        note: "Christmas Eve",
        timeframe: "All day",
        schedule_id: 1,
        users_events_id: 2
      }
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