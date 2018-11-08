# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:username` - returns the a user's information
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `channels`
* `GET /api/channels` - returns relevant channels (filtered by data/params)
* `GET /api/channels/:name` - returns channel's information
* `POST /api/channels` - creates a channel
* `PATCH /api/channels/:name` - edit a channel
* `DELETE /api/channels/:name` - delete a channel
### `videos`
* `GET /api/videos` - returns relevant videos (filtered by data/params)
* `GET /api/videos/:id` - returns videos information
* `POST /api/videos` - creates a videos
* `PATCH /api/videos/:id` - edit a video
* `DELETE /api/videos/:id` - delete a video
### `comments`
* `GET /api/videos/:video_id/comments` - returns comments on a video
* `POST /api/videos/:video_id/comments` - creates a comment on a video
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment
### `likes`
* `POST /api/videos/:video_id/likes` - like/dislike a video
* `DELETE /api/videos/:video_id/likes` - unlike/undislike a video
* `POST /api/comments/:comment_id/likes` - like/dislike a comment
* `DELETE /api/comments/:comment_id/likes` - unlike/undislike a comment

Note: likes does not include a GET route because we will get likes through the `api/videos/show.json.jbuilder` and `api/comments/show.json.jbuilder` view. See [Sample State](https://github.com/ssoonmi/MiTube/wiki/Sample_State)