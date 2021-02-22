

Schema for Postgresql using Sequelize ORM

![alt text](https://github.com/Ace-0101/capture-it-website/blob/main/Screenshot%202021-02-20%20160902.png?raw=true)

## Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| firstName      | varchar   | not null              |
| lastName       | varchar   | not null              |
| picture        | url       |                       |
| email          | email     | unique, not null      |
| bio            | text      |                       |
| hashedPassword | BINARY    | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |


## Products

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| picture     | URL       | not null              |
| description | text      |                       |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |


## ProductMakers

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| productId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |


## Comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| comment     | varchar   | not null              |
| productId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |


## follower

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |


