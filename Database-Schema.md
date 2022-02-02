### `users`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| username      | varchar   | not null, unique          |
| hashedPassword      | varchar   | not null                  |
| email         | varchar   | not null, unique          |
| createdAt    | timestamp | not null                  |