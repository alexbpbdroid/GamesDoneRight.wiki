Our components are organized as follows:
* `Root`
    * `App`
       * `NavBar`
       * (main component goes here)
       * `Footer`

The following routes, defined in `App`, will render components after `NavBar` and `Footer`.

* `/`
    * `Splash / Carousel`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/game/:id`
    * `GameInfo`
    * `GameReviews`
* `/user/cart`
    * `CartList`
      * `CartItems`
* `/user/library`
    * `GameList`
      * `Games`
* `/user/wishlist`
    * `WishList`
      * `WishListItems`