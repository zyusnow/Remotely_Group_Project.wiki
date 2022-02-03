# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## `/`
### Splash Page/ Home Page
- GET `/`

## `/session`
### Users - Login and Logout
- Login - POST `/api/session`
- Logout - DELETE `/api/session`

## `/users`
### Users - Signup
- Signup - POST `/api/users`

## `/products`
### Products page
- View products - GET `/api/products`
- Add products - POST `/api/products`
- View a specific product - GET `/api/products/<int:productId>`
- Edit a product - PUT `/api/products/<int:productId>`
- Delete a product - DELETE `/api/products/<int:productId>`

### Search
- Search for a product based on keyword - GET `/api/products/search`

## `/carts`
### Cart page
- View cart - GET `/api/carts/<int:cartId>`
- Add a cart - POST `/api/carts/<int:cartId>`
- Edit a cart - PUT `/api/carts/<int:cartId>`
- Empty cart - DELETE `/api/carts/<int:cartId>`

## `/reviews`
### Reviews
- View reviews on a product - GET `/api/products/<int:productId>/reviews`
- Add review on a product - POST `/api/products/<int:productId>/reviews`
- Edit a review - PUT `/api/reviews/<int:reviewId>`
- Delete a review - DELETE `/api/reviews/<int:reviewId>`

## `/categories`
### Categories
* View products based on Category - GET `/api/categories/<int:categoryId>/products`

# Bonus
## `/orders`
### Orders
- View list of orders pertaining to a user - GET `/api/orders`
- View a specific order - GET `/api/orders/<int:orderId>`