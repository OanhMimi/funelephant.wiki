### Postgres Database Schema

## Users 
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| first_name      | string    | not null, indexed, unique |
| last_name       | string    | not null, indexed         |
| email           | string    | not null, indexed         |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* index on first_name 
* index on last_name
* has_one shopping_session
* has_many comments
* has_one payment

## Cart items
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| session_id  | integer   | not null, indexed, unique |
| product_id  | integer   | not null                  |
| quantity    | integer   | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* session_id is indexed 
* belongs to product
* belongs to session

## Shopping session
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, indexed, foreign key |
| total       | float     | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* index on user_id
* user_id references user
* belongs to user

## Product
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| category    | string    | not null              |
| price       | float     | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* name, unique: true
* has one cart_item

## Comments 
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| product name | string    | not null, unique      |
| rating       | integer   | not null              |
| text         | string    | not null              |
| date         | integer   | not null              |
| user_id      | integer   | not null, unique      |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* product_name, unique: true
* belongs to user

## Payment Details
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| product_name | string    | not null, unique      |
| balance      | integer   | not null              |
| payment_type | string    | not null              |
| user_id      | integer   | not null, unique      |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* product_name, unique: true
* user_id references user
* belongs to user
