
![Database Schema Visual](https://res.cloudinary.com/dprnsux1z/image/upload/v1643761533/Etsy_Shop_v64j5v.png)

### `users`

| column name    | data type | details                   |
| ---            | ---       | ---                       |
| id             | int       | not null, pk, increment   |
| username       | varchar   | not null, unique          |
| hashedPassword | varchar   | not null                  |
| email          | varchar   | not null, unique          |
| createdAt      | timestamp | not null                  |

### `products`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| userId      | int       | not null, foreign key   |
| image       | string    |                         |
| price       | int       | not null                |
| title       | string    | not null                |
| description | string    |                         |
| quantity    | int       |                         |
| categoryId  | int       | foreign key             |

* `categoryId` references `categories` table
* `userId` references `users` table

### `order_items`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| productId   | int       | not null, foreign key   |
| orderId     | int       | not null, foreign key   |
| quantity    | int       | not null                |

* `productId` references `products` table
* `orderId` references `orders` table

### `orders`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| userId      | int       | not null, foreign key   |

* `userId` references `users` table

### `reviews`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| productId   | int       | not null, foreign key   |
| userId      | int       | not null, foreign key   |
| rating      | int       | not null                |
| comment     | string    |                         |

* `productId` references `products` table
* `userId` references `users` table

### `categories`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| name        | string    |                         |

### `carts`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| userId      | int       | not null, foreign key   |

* `userId` references `users` table

### `cart_items`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| productId   | int       | not null, foreign key   |
| cartId      | int       | not null, foreign key   |
| quantity    | int       | not null                |

* `productId` references `products` table
* `cartId` references `carts` table