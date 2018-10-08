# Sample State
***
```js
{
  entities: {
    users: {
      17: {
        id: 17,
        username: "jose",
        authoredCommentIds: [],
        followerIds: [],
        followeeIds: [],
        authoredSongIds: [],
        img_url: "",
      }
    },
    comments: {
    },
    songs: {
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    songForm: ["Missing Required field/s"],
    commentForm: ["Comment body cannot be blank"]
  },
  session: {
    currentUserId: 17
  }
}
```