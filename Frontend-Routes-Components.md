# Frontend Routes and Components
---
##### Components are organized as follows:
* `Root`
   * `App`
      * `NavBar`
      * (main component)
      * `Footer`
#### The following routes, defined in App, will render components between `NavBar` and `Footer`
* `/`
   * `LandingPage`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/users`
   * `UserSearchBarComponent`
   * `UserIndex`
      * `UserIndexItem`
* `/users/:id`
   * `UserShow`
   * `SongIndex`
      * `SongIndexItem`
* `/users/:id/edit`
   * `UserForm`
* `/songs`
   * `SongSearchBarComponent`
   * `SongIndex`
      * `SongIndexItem`
* `/songs/:id`
   * `SongShow`
   * `CommentForm`
   * `CommentIndex`
      * `CommentIndexItem`
* `/songs/:id/edit`
   * `SongForm`
* `/songs/:song_id/comments`
   * `SongShow`
   * `CommentForm`
   * `CommentIndex`
      * `CommentIndexItem`