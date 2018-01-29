
# users

| Column Name     | Data Type| Details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| session_token   | string   | not null, indexed         |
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

---
# playlist_songs
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| playlist_id | integer   | not null, indexed, foreign key |
| song_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

# album_songs
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| album_id    | integer   | not null, indexed, foreign key |
| song_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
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


# user_albums
Albums added to user Library

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| album_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


# user_artists
Albums added to user Library

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| artist_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
