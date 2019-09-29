```
{
  entities: {
    Servers: {
      1: {
        id: 1,
        name: Thieves' Guild",
        ownerId: 11,
        imgUrl: "www.cool-pic.com"
        channelIds: [1,2]
        memberIds: [3,5,7]
      },
      2: {
        id: 2,
        name: "Frag Team Four",
        ownerId: 14,
        channelIds: [2,3]
        memberIds: [1,2,5]
      },
      3: {
        id: 3,
        name: "FaZe Clan",
        channelIds: [1,4,5]
        memberIds: [1,2,5]
      }
    },
    users: {
      5: {
        id: 5,
        username: "hotshotGG",
        authoredMessageIds: [1, 3],        
      },
      3: {
        id: 3,
        username: "faker",
        authoredMessageIds: [2],
        avatarImgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    channels: {
      10: {
        serverId: 11,
        name: "general",
        messageIds: [1,2,3,4,5],
        memberIds: [2,3,5]
      },
      11: {
        serverId: 25,
        name: "random",
        messages: [6,7,9,10],
        memberIds: [2,3,5]
      },
      12: {
        serverId: 25,
        messages: [11,12,14]
        memberIds: [2,3,5]
      },
    },
  messages: {
     25: {
        body: "I can't believe you've done this",
        author_id: 5,
        channel_id: 2,
        created_at: Datetime
       },
     28: {
        body: "Good Game, well played.",
        author_id: 8,
        channel_id: 3,
        created_at: Datetime
      },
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