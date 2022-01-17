```

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "DemoUser",
        email: "demo@gmail.com",
        imageUrl: "test.png",
      },

      10: {
        id: 10,
        username: "brianko",
        email: "brian@gmail.com",
        imageUrl: "brian.png",
      },

      20: {
        id: 20,
        username: "darren",
        email: "darren.aa.com",
        imageUrl: "darren.png",
      }
    },

    servers: {
      1: {
        id: 1,
        owner_id: 10,
        name: "AA Cohort Oct 25",
        imageUrl: "server1.png", 
      },

      10: {
        id: 10,
        owner_id: 20,
        name: "Beard Fun",
        imageUrl: "server10.png",
      }
    },

    channels: {
      1: {
        id: 1,
        server_id: 1,
        name: "general"
      },

      2: {
        id: 2,
        server_id: 10,
        name: "general"
      },

      3: {
        id: 3,
        server_id: 10,
        name: "beard maintenance"
      }
    },

    memberships: {
      1: {
        id: 1,
        user_id: 1,
        server_id: 10
      },

      2: {
        id: 2,
        user_id: 1,
        server_id: 10
      },

      3: {
        id: 3,
        user_id: 20,
        server_id: 10
      }
    },

    friendships: {
      1: {
        id: 1,
        user_id: 1,
        friend_id: 10
      }
    },

    directMessages: {
      1: {
        id: 1,
        sender_id: 1,
        friend_id: 10,
        body: "hello"
      },
      
      2: {
        id: 2,
        sender_id: 10,
        friend_id: 20,
        body: "hi"
      }
    },

    messages: {
      1: {
        id: 1,
        sender_id: 1,
        channel_id: 2,
        body: "hey everyone"
      },

      2: {
        id: 2,
        sender_id: 10,
        channel_id: 2,
        body: "how's it going everybody!"
      }
    }

  },

  ui: {
    loading: false,
    modal: false
  },

  session: {
    current_user_id: 1
  },

  errors: {
    login: ["Invalid email or password"]
  }
}

```