```
{
  entities: {
    Servers: {
      1: {
        id: 1,
        name: Thieves' Guild",
        ownerId: 11,
        imgUrl: "www.cool-pic.com"
        servers: [1,2]
      },
      2: {
        id: 2,
        name: "Frag Team Four",
        ownerId: 14,
        channels: [2,3]
      },
      3: {
        id: 3,
        name: "FaZe Clan",
        channels: [1,4,5]
      }
    },
    users: {
      5: {
        id: 5,
        username: "hotshotGG",
        authoredMessages: [1, 3],        
      },
      3: {
        id: 3,
        username: "faker",
        authoredMessages: [2],
        avatarImgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    channels: {
      10: {
        serverId: 11,
        messages: [1,2,3,4,5]
      },
      11: {
        serverId: 25,
        messages: [6,7,9,10]
      },
      12: {
        serverId: 25,
        messages: [11,12,14]
      },
    }
  },
  ui: {
   
  },
  errors: {
    login: ["Incorrect login credentials"],
  },
  session: { 
    currentUserId: 25 
  }
}
```