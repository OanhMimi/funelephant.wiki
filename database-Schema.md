### Postgres Database Schema

## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Cart
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| session_id  | integer   | not null, indexed, unique |
| product_id  | integer   | not null                  |
| quantity    | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## Product
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| category    | string    | not null              |
| price       | float     | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## Rating
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| product name | string    | not null, unique      |
| rating       | integer   | not null              |
| user_id      | integer   | not null, unique      |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

## Comments
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| product name | string    | not null, unique      |
| text         | string    | not null              |
| date         | integer   | not null              |
| user_id      | integer   | not null, unique      |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

## Payment Details
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| product name | string    | not null, unique      |
| balance      | integer   | not null              |
| payment type | string    | not null              |
| user_id      | integer   | not null, unique      |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |
