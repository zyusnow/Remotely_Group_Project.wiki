# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Products
- Delete a product - DELETE `/api/products/<int:productId>`

## Cart
- Edit a cart - PUT `/api/carts/<int:cartId>`
- Empty cart - DELETE `/api/carts/<int:cartId>`

## Reviews
- Add review on a product - POST `/api/products/<int:productId>/reviews`
- Edit a review - PUT `/api/reviews/<int:reviewId>`
- Delete a review - DELETE `/api/reviews/<int:reviewId>`
