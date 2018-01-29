
# users

| Column Name     | Data Type| Details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed, unique |
| img_path        | string   | not null                  |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

# playlists
| Column Name| Data Type  | Details                        |
|------------|------------|--------------------------------|
| id         | integer    | not null, primary key          |
| title      | string     | not null, indexed              |
| author_id  | integer    | not null, indexed, foreign key |
| img_path   | string     | not null                       |
| created_at | datetime   | not null                       |
| updated_at | datetime   | not null                       |
* `author_id` references `author`
* index on [:title, :author_id], unique: true

# songs
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed              |
| artist_id   | integer   | not null, indexed, foreign key |
| album_id    | integer   | indexed, foreign key           |
| duration    | integer   | not null                       |
| year        | integer   | not null                       |
| song_path   | string    | not null                       |
| img_path    | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `artist_id` references `artist`
* `album_id` references `album`

# albums
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed              |
| artist_id   | integer   | not null, indexed, foreign key |
| img_path    | string    | not null                       |
| year        | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `artist_id` references `artist`

# artists
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed              |
| img_path    | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

---
# playlist_songs
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| playlist_id | integer   | not null, indexed, foreign key |
| song_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `playlist_id` references `playlist`
* `song_id` references `song`
+ index on [:playlist_id, :song_id], unique: true


# album_songs
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| album_id    | integer   | not null, indexed, foreign key |
| song_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
+ index on [:album_id, :song_id], unique: true
* `album_id` references `album`
* `song_id` references `song`

---
# follows
Polymorphic association allowing users to follow:
Playlists, Artists and other Users

| Column Name   | Data Type | Details                           |
|---------------|-----------|-----------------------------------|
| id            | integer   | not null, primary key             |
| user_id       | integer   | not null, indexed, foreign key    |
| followable_id | integer   | polymorphic, indexed, foreign_key |
| created_at    | datetime  | not null                          |
| updated_at    | datetime  | not null                          |
* `user_id` references `user`
* `followable_id` references `Playlists`, `Artists` or `Users`

---
# Joins Tables for User's Library

# user_songs
Songs added to user Library

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| song_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references `user`
* `song_id` references `song`


# user_albums
Albums added to user Library

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| album_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references `user`
* `album_id` references `album`

# user_artists
Albums added to user Library

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| artist_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* `user_id` references `user`
* `artist_id` references `artist`
