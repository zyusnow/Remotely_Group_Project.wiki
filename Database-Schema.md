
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
| description | string    |                         |
| quantity    | int       |                         |
| categoryId  | int       | foreign key             |

### `order_items`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| productId   | int       | not null, foreign key   |
| orderId     | int       | not null, foreign key   |

### `orders`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| userId      | int       | not null, foreign key   |

### `reviews`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| productId   | int       | not null, foreign key   |
| userId      | int       | not null, foreign key   |
| rating      | int       | not null                |
| comment     | string    |                         |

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

### `cart_items`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| productId   | int       | not null, foreign key   |
| cartId      | int       | not null, foreign key   |
| quantity    | int       | not null                |