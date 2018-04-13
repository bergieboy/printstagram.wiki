## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |
| `name`            | string    |                           |
| `bio`             | string    |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `img_url` is the users profile picture
* `users` have many `photos`
* `users` have many `followers`

## `user_followers` [BONUS]
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `follower_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references a user
* `follower_id` references a user

## `photos`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `img_url`  | string    | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `author_id` references the user
* `photo` belongs to a `user`

## `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `photo_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user_id` references a user
* `photo_id` references a photo
* index on `[:photo_id, :user_id], unique: true`

## `comments`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `photo_id`   | integer   | not null, indexed, foreign key |
| `body`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user_id` references a user
* `photo_id` references a photo