# User-facing routes

## `/login`
### Log in page
* `GET /login`
* `POST /login`

## `/signup`
### Sign up page
* `GET /signup`
* `POST /signup`

## `/`

## `/products`
### Products page
* View products - GET `/products`
* Add a product - POST `/products`
* View a specific product and its details - GET `/products/<int:productId>`
* Edit a product - PUT `/products/<int:productId>`
* Delete a product - DELETE `/products/<int:productId>`

## `/carts`
### Cart page
* View cart - GET `/carts/<int:cartId>`
* Edit a cart - PUT `/carts/<int:cartId>`
* Empty cart - DELETE `/carts/<int:cartId>`

## `/reviews`
### Reviews
* View reviews on a product - GET `/products/<int:productId>/reviews`
* Add a review on a product - POST `/products/<int:productId>/reviews`
* Edit a review - PUT `/reviews/<int:reviewId>`
* Delete a review - DELETE `/reviews/<int:reviewId>`

## `/categories`
### Categories
* View products based on Category - GET `/categories/<int:categoryId>/products`

# Bonus
## `/orders`
### Orders
* View list of orders pertaining to a user - GET `/orders`
* View a particular order - GET `/orders/<int:orderId>`