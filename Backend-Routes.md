## HTML
  * `GET /StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information
* `POST /api/users` - sign up

### `sessions`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `games`
* `GET /api/games` - returns game titles and price
* `GET /api/games/:id` - returns single game info

### `genres`
* `GET /api/genres` - returns information for games of select genres

### `reviews`
* `POST /api/reviews` - creates a review

### `wishlists`
* `GET /api/users/:id/wishlist` - returns all games on user's wishlist
* `POST /api/users/:id/wishlist` - add game to user's wishlist



