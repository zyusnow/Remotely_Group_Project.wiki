# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
- `Signup` - POST `/api/users`
- `Login` - POST `/api/session`
- `Logout` - DELETE `/api/session`

## Products
- View products - GET `/api/products`
- Add products - POST `/api/products`
- View a specific product - GET `/api/products/<int:productId>`
- Edit a product - PUT `/api/products/<int:productId>`
- Delete a product - DELETE `/api/products/<int:productId>`

## Cart
- View cart - GET `/api/carts/<int:cartId>`
- Edit a cart - PUT `/api/carts/<int:cartId>`
- Empty cart - DELETE `/api/carts/<int:cartId>`

## Reviews
- View reviews on a product - GET `/api/products/<int:productId>/reviews`
- Add review on a product - POST `/api/products/<int:productId>/reviews`
- Edit a review - DELETE `/api/reviews/<int:reviewId>`
- Delete a review - PUT `/api/reviews/<int:reviewId>`

## Categories
- View products based on Category - GET `/api/categories/products`

# Bonus
## Orders
- View list of orders pertaining to a user - GET `/api/orders`
- View a particular order - GET `/api/orders/<int:orderId>`