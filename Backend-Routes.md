# Backend Routes
## HTML
* `GET /` - `StaticPagesController#root`
## API Endpoints
**`users`**
* `GET /api/users` - Home page
* `POST /api/users` - Sign up

**`session`**
* `POST /api/session` - Sign in
* `DELETE /api/session` - Sign out

**`products`**
* `GET /api/products` - All products
* `GET /api/products/:id` - One product

**`carts`**
* `GET /api/users/:userId/carts/:cartId` - One cart
* `POST /api/users/:userId/carts` - Add cart

**`cart products`**
* `GET /api/carts/:cartId/cart_products/` - All cart items
* `GET /api/carts/:cartId/cart_products/:cartProductId` - One cart item
* `PATCH /api/carts/:cartId/cart_products/:cartProductId` - Update quantity of cart item
* `DELETE /api/carts/:cartId/cart_products/:cartProductId` - Remove cart item

**`reviews`**
* `POST /api/reviews` - Add review
* `PATCH /api/reviews/:id` - Update review
* `DELETE /api/reviews/:id` - Remove review

**`categories`**
* `GET /api/categories` - All categories
* `GET /api/categories/:id` - One category
