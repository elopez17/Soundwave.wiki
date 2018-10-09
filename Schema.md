# Database Schema
---

### `Users`
| column name    | data type | details
|     ---        |   :---:   |   ---   |
| `id`            | integer  | not null, primary key
`username`        | string   | not null, indexed, unique
`email`           | string   | not null, indexed, unique
`password_digest` | string   | not null
`session_token`   | string   | not null, indexed, unique
`created_at`      | datetime | not null
`updated_at`      | datetime | not null
* a user has many songs
* a user has many comments


### `Comments`
| column name | data type | details
|---         |:---:     |--- |
| `id`       | integer  | not null, primary key
`body`       | text     | not null
`user_id`    | integer  | not null, indexed, foreign key
`song_id`    | integer  | not null, indexed, foreign key
`song_timestamp`| integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
* a comment belongs to a user (`user_id`)
* a comment belongs to a song (`song_id`)


### `Songs`
| column name   | data type | details
|---            |:---:     |---|
`id`            | integer  | not null, primary key
`song_api_info` | string   | not null
`image_url`     | string   | not null
`user_id`       | string   | not null, foreign  key
`genre`         | string   | not null
`name`          | string   | not null
`created_at`    | datetime | not null
`updated_at`    | datetime | not null
* a song belongs to a user (`user_id`)
* a song has many comments