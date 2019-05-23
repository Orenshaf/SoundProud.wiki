# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `image_url`       | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `tracks`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `track_url`          | string    | not null, unique               |
| `image_url`          | string    |                                |
| `genre`              | string    | default: none, indexed         |
| `private`            | boolean   | default: false                 |
| `user_id`            | integer   | not null, indexed, foreign key |
| `likes`              | integer   | default: 0                     |  
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ index on `user_id`
+ index on `genre`
  
## `track_comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | text      | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `track_id`        | integer   | not null, indexed, foreign key |
| `track_time`      | time      | not null, foreign key          |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `track_id` references `tracks`
+ index on `user_id`
+ index on `track_id`
+ dependent on `track`

## `comment replies`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | text      | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `parent_cmt_id`   | integer   | foreign key                    |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `parent_cmt_id` references `track_comments`
+ index on `user_id`
+ index on `parent_cmt_id`
+ dependent on `parent_cmt_id`


## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `track_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `user_id`
+ index on `track_id`