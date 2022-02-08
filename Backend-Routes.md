# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## `/`
### Splash Page/ Home Page
- GET `/`

## `/auth`
### Users - Login, Logout and Signup
- Authenticates user - GET `/api/auth/`
- Login - POST `/api/auth/login`
- Logout - GET `/api/auth/logout`
- Signup - POST `/api/auth/signup`
- Unauthorized - POST `/api/auth/unauthorized`

## `/users`
### Users page
- GET `/api/users`
- GET `/api/<int:id>`

## `/products`
### Products page
- View products - GET `/api/products`
- Add products - POST `/api/products`
- View a specific product - GET `/api/products/<int:productId>`
- Edit a product - PUT `/api/products/<int:productId>`
- Delete a product - DELETE `/api/products/<int:productId>`

### Search
- Search for a product based on keyword - GET `/api/products/search`

## `/cart`
### Cart page
- View cart - GET `/api/cart/<int:cartId>`
- Add a cart - POST `/api/cart/<int:cartId>`
- Edit a cart - PUT `/api/cart/<int:cartId>`
- Empty cart - DELETE `/api/cart/<int:cartId>`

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