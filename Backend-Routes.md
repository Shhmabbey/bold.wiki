# Backend Routes
## HTML
* `GET` / - `StaticPagesController#root`
## API Endpoints
**`users`**
* `GET /api/users` - Home page
* `POST /api/users` - Sign up

**`session`**
* `POST /api/session` - Sign in
* `DELETE /api/session` - Sign out

**`products`**
* `GET /api/products` - All products
* `GET /api/products/:id` - One Product

**`cart`**
* `GET /api/cart/:id` - All cart items
* `POST /api/cart` - Add product as cart item
* `UPDATE /api/cart/:id` - Update quantity of cart item
* `DELETE /api/cart/:id` - Remove cart item
