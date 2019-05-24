# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of uploaded and liked tracks and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `tracks`
+ `GET /api/tracks` - returns relevant tracks (filtered by `data`/`params`)
+ `GET /api/tracks/:id` - returns tracks
+ `POST /api/tracks` - creates a track
+ `PATCH /api/tracks/:id` - edit a track
+ `DELETE /api/tracks/:id` - remove a track

### `track comments`
+ `POST /api/comments` - creates a comment 
+ `DELETE /api/comments/:id` - remove a comment

### `comment replies`
+ `POST /api/replies` - creates a reply
+ `DELETE /api/replies/:id` - remove a reply

### `likes`
+ `POST /api/tracks/:track_id/likes` - like a track
+ `DELETE /api/tracks/:track_id/likes` - unlike a track

Note: track comments, comment replies and likes does not include a `GET` route because we will have these routes render the `api/tracks/show.json.jbuilder` view. See [Sample State](sample-state).3