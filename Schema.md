## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `games`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `title`       | string    | not null, indexed, unique |
| `price`       | integer   | not null                  |
| `size`        | integer   | not null                  |
| `description` | text      | not null                  |
| `avg_rating`  | integer   | not null                  |
| `esrb_rating` | string    | not null                  |
| `developer`   | string    | not null                  |
| `publisher`   | string    | not null                  |
| `requirements`| text      | not null                  |
| `genre`       | string    | not null                  |
| `released`    | datetime  | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |
* index on `title, unique: true`

## `genres`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary_key          |
| `genre`     | string    | not null, indexed, unique      |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* index on `genre`

## `games_genres`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary_key          |
| `game_id`   | integer   | not null, indexed, foreign_key |
| `genre_id`  | integer   | not null, indexed, foreign_key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* index on `game_id`
* index on `genre_id`

## `libraries`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary_key          |
| `owner_id`  | integer   | not null, foreign_key          |
| `game_id`   | integer   | not null, indexed, foreign_key |
| `purchased` | date      | not null                       |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* `owner_id` references `users`
* `game_id` references `games`
* index on `owner_id`
* index on `game_id`

## `reviews`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `title`     | text      | not null                       |
| `stars`     | integer   | not null                       |
| `body`      | text      | not null                       |
| `author_id` | integer   | not null, indexed, foreign_key |
| `game_id`   | integer   | not null, indexed, foreign_key |
| `date`      | date      | not null                       |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* `author_id` references `users`
* `game_id` references `games`
* index on `author_id`
* index on `game_id`

## `shopping_carts`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign_key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* `user_id` references `users`
* index on `user_id`


## `shopping_carts_games`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary_key          |
| `cart_id`   | integer   | not null, indexed, foreign_key |
| `game_id`   | integer   | not null, indexed, foreign_key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* `cart_id` references `shopping_carts`
* `game_id` references `games`
* index on `cart_id`
* index on `game_id`

## `wishlists`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary_key          |
| `user_id`   | integer   | not null, indexed, foreign_key |
| `game_id`   | integer   | not null, indexed, foreign_key |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
* `user_id` references `users`
* `game_id` references `games`
* index on `user_id`
* index on `game_id`