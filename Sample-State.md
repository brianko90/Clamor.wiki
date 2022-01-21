```javascript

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
        ownerId: 10,
        name: "AA Cohort Oct 25",
        imageUrl: "server1.png", 
      },

      10: {
        id: 10,
        ownerId: 20,
        name: "Beard Fun",
        imageUrl: "server10.png",
      }
    },

    channels: {
      1: {
        id: 1,
        serverId: 1,
        name: "general"
      },

      2: {
        id: 2,
        serverId: 10,
        name: "general"
      },

      3: {
        id: 3,
        serverId: 10,
        name: "beard maintenance"
      }
    },

    serverMemberships: {
      1: {
        id: 1,
        userId: 1,
        serverId: 10
      },

      2: {
        id: 2,
        userId: 1,
        serverId: 10
      },

      3: {
        id: 3,
        userId: 20,
        serverId: 10
      }
    },

    friendships: {
      1: {
        id: 1,
        userId: 1,
        friendId: 10
      }
    },

    directMessages: {
      1: {
        id: 1,
        senderId: 1,
        dmId: 1,
        body: "hello"
      },

      2: {
        id: 2,
        senderId: 10,
        dmId: 1,
        body: "hi"
      }
    },

    messages: {
      1: {
        id: 1,
        senderId: 1,
        channelId: 2,
        body: "hey everyone"
      },

      2: {
        id: 2,
        senderId: 10,
        channelId: 2,
        body: "how's it going everybody!"
      }
    }

  },

  ui: {
    loading: false,
    modal: false
  },

  session: {
    currentUserId: 1
  },

  errors: {
    login: ["Invalid email or password"]
  }
}

```