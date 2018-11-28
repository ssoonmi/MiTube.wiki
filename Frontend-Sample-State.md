```javascript
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "miss_fortune",
        authoredCommentIds: [1, 3]
      },
      25: {
        id: 25,
        username: "jinx",
        ownedChannelIds: [1],
        subscribedChannelIds: [2],
        viewedVideoIds: [1, 2, 3],
        likedVideoIds: [2],
        likedCommentIds: [1, 3],
        authoredCommentIds: [2],
        createdAt: "2018-10-20T01:30:10+5:45"
      }
    }
    channels: {
      1: {
        id: 1,
        name: "league",
        authorId: 25,
        videoIds: [1,2]
        numSubscribers: 5
        numViews: 10,
        createdAt: "2018-10-21T12:45:00+5:45"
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
        title: "Worlds Finals 2018 Fnatic vs. IG Game 1",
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
        title: "Worlds Finals 2018 Fnatic vs. IG Game 2",
        description: "When your all isn't enough",
        numViews: 4,
        createdAt: "2018-10-22T15:06:03+5:45"
      },
      3: {
        id: 1,
        url: "https://www.youtube.com/watch?v=7XexqRIbtLU",
        channelId: 2,
        title: "Worlds Finals 2018 Fnatic vs. IG Game 3",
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
        numDislikes: 0,
        createdAt: "2018-10-23T15:06:03+5:45"
      },
      2: {
        id: 2,
        body: "this was a fun game to watch! :D",
        videoId: 2,
        authorId: 25,
        numLikes: 3,
        numDislikes: 1,
        createdAt: "2018-10-24T15:06:03+5:45"
      },
      3: {
        id: 3,
        body: "Guess Fnatic isn't going to win worlds",
        videoId: 2,
        authorId: 11,
        numLikes: 1,
        numDislikes: 0,
        createdAt: "2018-10-25T15:06:03+5:45"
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