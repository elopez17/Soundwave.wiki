# Sample State
***
```js
{
  entities: {
    users: {
      17: {
        id: 17,
        username: "jose",
        email: "jose1958@gmail.com",
        authoredCommentIds: [1],
        followerIds: [],
        followeeIds: [],
        authoredSongIds: [3],
        img_url: "",
      }
    },
    comments: {
      1: {
        id: 1,
        body: "my new song!"
        authorId: 17,
        songId: 3,
        song_timestamp: 60
      }
    },
    songs: {
      3: {
        id: 3,
        name: "tomorrow",
        genre: "jazz",
        authorId: 17,
        img_url: "",
        api_info: ""
      }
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