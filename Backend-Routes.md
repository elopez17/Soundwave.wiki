# Backend Routes
---
### HTML
***
* `GET /` `StaticPagesController#root`

### API Endpoints
***
#### `Users`
* `GET /api/users` - returns relevant users (filtered by data/params)
* `GET /api/users/:id` - returns a user
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit profile
#### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
#### `songs`
* `GET /api/songs` - returns relevant songs (filtered by data/params)
* `GET /api/songs/:id` - returns a song
* `POST /api/songs` - create a song
* `PATCH /api/songs/:id` - edit a song
* `DELETE /api/songs/:id` - remove a song
#### `comments`
* `GET /api/songs/:song_id/comments` - returns comments of a song 
* `GET /api/songs/:song_id/comments/:id` - returns a comment of a song 
* `POST /api/songs/:song_id/comments` - create a comment
* `PATCH /api/songs/:song_id/comments/:id` - edit a post
* `DELETE /api/songs/:song_id/comments/:id` - remove a post