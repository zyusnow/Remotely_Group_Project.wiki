
![Database Schema Visual](https://res.cloudinary.com/dprnsux1z/image/upload/v1643761533/Etsy_Shop_v64j5v.png)

### `users`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| username      | varchar   | not null, unique          |
| hashedPassword      | varchar   | not null                  |
| email         | varchar   | not null, unique          |
| createdAt    | timestamp | not null                  |

### products



### order_items

### orders

### reviews

### categories

### carts

### cart_items

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| productId   | int       | not null                |
| cartId      | int       | not null                |
| quantity    | int       | not null                |