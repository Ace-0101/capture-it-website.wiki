

Schema for Postgresql using Sequelize ORM

![alt text](https://github.com/Ace-0101/capture-it-website/blob/main/database-schema.png?raw=true)

## Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| username       | varchar   | not null              |
| picture        | url       |                       |
| email          | email     | unique, not null      |
| bio            | text      |                       |
| hashedPassword | BINARY    | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |

* Sequelize `belongsToMany` `followers` through `followers` association 
* Sequelize `hasMany` `Comments` association 
* Sequelize `hasMany` `Products` association 

## Products

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| picture     | URL       | not null              |
| description | text      |                       |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* Sequelize `belongsTo` `Users` association 
* Sequelize `belongsToMany` `Users` through `ProductMakers` association
* Sequelize `belongsTo` `Comments` association 

## ProductMakers

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| productId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* productId `references` `Products` table
* userId `references` `Users` table
* Sequelize `belongsTo` `Products` association
* Sequelize `belongsTo` `Users` association

## Comments

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| comment     | varchar   | not null              |
| productId   | integer   | not null              |
| userId      | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* sequelize `belongsTo` `Products` association
* sequelize `belongsTo` `Users` association
* productId `references` `Products` table
* userId `references` `Users` table

## followers

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | not null              |
| followerId  | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* sequelize `belongsTo` `Users` association
* userId `references` `Users` table
* followerId `references` `Followers` table
