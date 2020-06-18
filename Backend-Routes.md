## HTML
  * `GET /StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `reviews`
* `GET /api/reviews` - returns relevant review (filtered by data/params)
* `GET /api/reviews/:id` - returns review
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review

### `wishlists`
* `GET /api/users/:id/wishlist` - returns a user's wishlist items
* `POST /api/users/:id/wishlist` - add game to user's wishlist

### `libraries`
* `GET /api/users/:id/library` - returns a user's library items
* `POST /api/users/:id/library` - add game to user's library

### `shopping_carts`
* `GET /api/users/:id/cart` - returns a user's cart items
* `POST /api/users/:id/cart` - add game to user's cart