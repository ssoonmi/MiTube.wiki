# Database Schema
## Tables
* [users](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#users)
* [channels](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#channels)
* [videos](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#videos)
* [comments](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#comments)
* [likes](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#likes)
* [tags](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#tags)
* [taggings](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#taggings)
### Bonus Tables
* [subscriptions](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#subscriptions)
* [views](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#views)
* [categories](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#categories)
* [category_tags](https://github.com/ssoonmi/MiTube/wiki/Database-Schema#category_tags)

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
* `active_storage` relation: `icon` image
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
* `active_storage` relations: `icon` image, `splash` image
## `videos`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`description`|text|not null|
|`channel_id`|integer|not null, indexed, foreign key|
|`url`|string||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `channel_id` references `channels`
* index on `channel_id`
* `active_storage` relations: video `file`, `thumbnail` image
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
* index on `user_id`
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
## `tags`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`name`|string|not null|
* index on `name`
## `taggings`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`tag_id`|integer|not null, indexed, foreign key|
|`taggable_type`|string|not null, indexed|
|`taggable_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `tag_id` references `tags`
* `taggable_type` and `taggable_id` references polymorphic association
* index on `tag_id`
* index on `[taggable_type, taggable_id, tag_id], unique: true`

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
## `categories`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`name`|string|not null|
* index on `name`
## `category_tags`
| column name | data type | details |
|-------------|-----------|---------|
|`id`|integer|not null, primary key|
|`video_id`|integer|not null, foreign key|
|`category_id`|integer|not null, foreign key|
* `video_id` references `videos`
* `category_id` references `categories`
* index on `[video_id, category_id], unique: true`