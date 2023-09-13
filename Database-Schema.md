# **Database Schema**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique          |
| password    | string    | not null                  |
| email       | string    | not null, unique          |
| firstName   | string    | not null                  |
| lastName    | string    | not null                  |

## `restaurants`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| ownerId     | integer   | not null, foreign key |
| address     | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| country     | string    | not null              |
| name        | varchar   | not null              |
| priceRange  | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |
| avgRating   | integer   | not null              |


## `images`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| reviewId      | integer   | not null, foreign key |
| restaurantId  | integer   | not null, foreign key |
| url           | string    | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |


## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, foreign key          |
| restaurantId  | integer   | not null, foreign key          |
| review        | integer   | not null                       |
| stars         | integer   | not null                       |
| created_at    | datetime  | not null                       |
| updated-at    | datetime  | not null                       |


## `menuitem`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| restaurantId  | integer   | not null, foreign key |
| menuItem      | string    | not null              |


## ![Untitled](https://github.com/JoshOJK/Welp-Project/assets/107436602/cee66ddb-8c9d-4a07-bd5e-22b8f4a8b9df)
