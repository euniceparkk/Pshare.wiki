# Database Schema
<a href="https://ibb.co/QYVskzR"><img src="https://i.ibb.co/KVgCDRk/new-database-schema.png" alt="new-database-schema" border="0"></a>

### `Users`
| column name     | data type   | details               |
|-----------------|-------------|-----------------------|
| `id`            | integer     | not null, primary key |
| first_name      | string(50)  | not null              |
| last_name       | string(50)  | not null              |
| email           | string(100) | not null, unique      |
| phone           | integer(10) | not null, unique      |
| birthday        | text        | not null              |
| hashed_password | string(255) | not null              |
| profile_img     | text        | not null              |
| cover_img       | text        | not null              |
| bio             | text        | not null              |
| location        | string(50)  | not null              |
| created_at      | datetime    | not null              |
| updated_at      | datetime    | not null              |
- A `user` hasMany `followers`
- A `user` hasMany `likes`
- A `user` hasMany `tweets`
- A `user` hasMany `replies`
- A `user` hasMany `bookmarks`
- A `user` belongsTo a `follower`


### `Tweets`
| column name  | data type    | details               |
|--------------|--------------|-----------------------|
| id           | integer      | not null, primary key |
| user_id      | integer      | not null              |
| content      | varchar(280) | not null              |
| image        | text         |                       |
| created_at   | datetime     | not null              |
- A `tweet` hasMany `likes`
- A `tweet` hasMany `replies`
- A `tweet` hasMany `bookmarks`
- A `tweet` belongsTo a `user`


### `Replies`
| column name  | data type    | details               |
|--------------|--------------|-----------------------|
| id           | integer      | not null, primary key |
| user_id      | integer      | not null              |
| tweet_id     | integer      | not null              |
| content      | varchar(280) | not null              |
| created_at   | datetime     | not null              |
- A `reply` belongsTo a `tweet`
- A `reply` belongsTo a `user`


### `Likes` 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| tweet_id    | integer   | not null              |
| created_at  | datetime  | not null              |
- A `like` belongsTo a `tweet`
- A `like` belongsTo a `user`


### `Bookmarks`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| tweet_id    | integer   | not null              |
| created_at  | datetime  | not null              |
- A `bookmark` belongsTo a `tweet`
- A `bookmark` belongsTo a `user`


### `Followers`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null              |
| follows_id   | integer   | not null              |
| created_at   | datetime  | not null              |
- A `follower` hasMany `users`
- A `follower` belongsTo a `user`