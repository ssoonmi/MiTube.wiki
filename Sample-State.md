```javascript
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "miss_fortune"
      },
      25: {
        id: 25,
        username: "jinx",
        ownedChannels: [1],
        subscribedChannels: [2],
        viewedVideos: [1, 2, 3],
        likedVideos: [2],
        likedComments: [1, 3],
        authoredComments: [2]
      }
    }
    channels: {
      1: {
        id: 1,
        name: "league",
        authorId: 25,
        videoIds: [1,2]
        numSubscribers: 5
        numViews: 10
      },
      2: {
        id: 2,
        name: "legends",
        authorId: 11,
        videoIds: [3]
        numSubscribers: 4
      }
    }
    videos: {
      1: {
        id: 1,
        url: "https://www.youtube.com/watch?v=xZLFVV2qxQQ",
        channelId: 1,
        commentIds: [],
        numLikes: 3,
        numDislikes: 0,
        description: "Beating all the rest",
        numViews: 11
      },
      2: {
        id: 1,
        url: "https://www.youtube.com/watch?v=-7ON55o3uJA",
        channelId: 1,
        commentIds: [1,2,3],
        numLikes: 2,
        numDislikes: 1,
        description: "When your all isn't enough",
        numViews: 4
      },
      3: {
        id: 1,
        url: "https://www.youtube.com/watch?v=7XexqRIbtLU",
        channelId: 2,
        commentIds: [],
        numLikes: 10,
        numDislikes: 2,
        description: "The first uninstallment of Caps",
        numViews: 12
      }
    }
    comments: {
      1: {
        id: 1,
        body: "lol what happened to Fnatic?",
        videoId: 2,
        authorId: 11,
        numLikes: 2,
        numDislikes: 0
      },
      2: {
        id: 2,
        body: "this was a fun game to watch! :D",
        videoId: 2,
        authorId: 25,
        numLikes: 3,
        numDislikes: 1
      },
      3: {
        id: 3,
        body: "Guess Fnatic isn't going to win worlds",
        videoId: 2,
        authorId: 11,
        numLikes: 1,
        numDislikes: 0
      }
    },
    
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}

```