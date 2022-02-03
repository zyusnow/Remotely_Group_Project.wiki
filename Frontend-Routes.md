# User-facing routes

## `/login`
### Log in page
* GET `/login`
* POST `/login`

## `/signup`
### Sign up page
* GET `/signup`
* POST `/signup`

## `/profile`
### Profile page
* GET `/profile`

## `/`
### Home page
* GET `/`

## `/products`
### Products page
* View products - GET `/products`
* Add a product - POST `/products`
* View a specific product and its details - GET `/products/<int:productId>`
* Edit a product - PUT `/products/<int:productId>`
* Delete a product - DELETE `/products/<int:productId>`

## `/cart`
### Cart page
* View cart - GET `/cart`
* Edit a cart - PUT `/cart`
* Empty cart - DELETE `/cart`

## `/categories`
### Categories
* View products based on Category - GET `/categories/<int:categoryId>/products`

# Bonus
## `/orders`
### Orders
* View list of orders pertaining to a user - GET `/orders`
* View a particular order - GET `/orders/<int:orderId>`