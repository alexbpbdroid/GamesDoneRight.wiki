## HTML
  * `GET /StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up

### `sessions`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `games`
* `GET /api/games` - returns game titles and price
* `GET /api/games/:id` - returns games information

### `reviews`
* `POST /api/reviews` - creates a review

### `wishlists`
* `GET /api/users/:id/wishlist` - returns all games on user's wishlist
* `POST /api/users/:id/wishlist` - add game to user's wishlist

### `libraries`
* `GET /api/users/:id/library` - returns a user's library of games
* `POST /api/users/:id/library` - add game to user's library

### `shopping_carts`
* `GET /api/users/:id/cart` - returns a user's cart items
* `POST /api/users/:id/cart` - add game to user's cart