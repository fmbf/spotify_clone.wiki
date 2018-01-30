# FS Spotify Clone - Routes

#### API Endpoints

###### users
+ `GET /api/users/:user_id` - returns a user's info for Search feature
+ `POST /api/users` - sign up
+ `PATCH /api/users/:user_id` - edit user info

###### `playlists`
+ `GET /api/playlists/?q=<query_string>` - returns relevant playlists matching query
+ `GET /api/playlists/:playlist_id` - returns playlist
+ `POST /api/playlists` - creates a playlist
+ `PATCH /api/playlists/:playlist_id` - edit a playlist
+ `DELETE /api/playlists/:playlist_id` - remove a playlist

###### `artists`
+ `GET /api/artists/?q=<query_string>` - returns relevant artists matching query
+ `GET /api/artists/:artist_id` - returns artist

###### `albums`
+ `GET /api/albums/?q=<query_string>` - returns relevant albums matching query
+ `GET /api/albums/:album_id` - returns album

###### `songs`
+ `GET /api/songs/?q=<query_string>` - returns relevant songs matching query
+ `GET /api/songs/:id` - returns song

###### `follows`
+ `GET /api/follows` - return followed sources for current user (polymorphic)
+ `GET /api/follows/:user_id` - return followed sources for specific user
+ `POST /api/follows` - follow a source (playlist, user, artist, etc)
+ `DELETE /api/follows/:current_user_id` - unfollow a source

###### `search`
+ `GET /api/search/?q=<query_string>` - returns relevant results matching query

###### `session`
+ `POST /api/session/` - Login
+ `DELETE /api/session/` - Logout

#### Frontend Routes:
+ `/` : spash (login/signup links)
+ `/login` : login
+ `/signup` : signup
+ `/playlists/:playlist_id` : playlist show
+ `/artists/:artist_id` : artist show
+ `/users/:user_id` : user show
+ `/albums/:album_id` : album show
+ `/search/results/:query_string` : search results show

#### Bonus:
+ `/browse` : redirect to `/browse/featured`
+ `/browse/featured` : featured show
+ `/browse/genres` : genres show
+ `/browse/newreleases` : newreleases show
+ `/browse/discover` : discover show

#### User Library:
+ `/library` : redirect to `/library/playlists`
+ `/library/playlists` : user's added playlists
+ `/library/songs` : user's added songs
+ `/library/albums` : user's added albums
+ `/library/artists` : user's added artists
+ `/daily-mix-hub` : user's custom daily mix
