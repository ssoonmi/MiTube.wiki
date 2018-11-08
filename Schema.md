# Database Schema
## Tables
* [users](https://github.com/ssoonmi/MiTube/wiki/Schema#users)
* [channels](https://github.com/ssoonmi/MiTube/wiki/Schema#channels)
* [videos](https://github.com/ssoonmi/MiTube/wiki/Schema#videos)
* [comments](https://github.com/ssoonmi/MiTube/wiki/Schema#comments)
* [likes](https://github.com/ssoonmi/MiTube/wiki/Schema#likes)
### Bonus Tables
* [subscriptions](https://github.com/ssoonmi/MiTube/wiki/Schema#subscriptions)
* [views](https://github.com/ssoonmi/MiTube/wiki/Schema#views)

## `users`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
## `channels`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed, unique|
|`description`|text|not null|
|`user_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id` references `users`
* index on `name, unique: true`
* index on `user_id`
## `videos`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`description`|text|not null|
|`url`|string|indexed, unique|
|`channel_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `channel_id` references `channels`
* index on `url, unique: true`
* index on `channel_id`
## `comments`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`body`|text|not null|
|`user_id`|integer|not null, foreign key|
|`video_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id` references `users`
* `video_id` references `videos`
* index on `video_id`
## `likes`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`positive`|boolean|not null|
|`user_id`|integer|not null, indexed, foreign key|
|`likeable_type`|string|not null, indexed|
|`likeable_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id` references `users`
* `likeable_type` and `likeable_id` references polymorphic association
* index on `user_id`
* index on `[likeable_type, likeable_id, user_id], unique: true`

# Bonus Tables
## `subscriptions`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`channel_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `channel_id` references `channels`
* `user_id` references `users`
* index on `[user_id, channel_id], unique: true`
* index on `channel_id`
* index on `user_id`
## `views`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`video_id`|integer|not null, indexed, foreign key|
|`user_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `video_id` references `videos`
* `user_id` references `users`
* index on `video_id`
* index on `user_id`