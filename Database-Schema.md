Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key, increment   |
| `username`        | string(50)    | not null, unique |
| `email`           | string(50)    | not null, unique |
| `hashedPassword`  | string.binary    | not null                  |
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |


- Sequelize `hasMany` `Review` association
- Sequelize `hasOne` `cartItem` association


## `Products`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string(100)    | not null                       |
| `description`               | string(500)    | not null                       |
| `price`              | int(50)  | not null |
| `amtLeft`            | int  | not null |
| `availability`            | boolean | not null |
| `imgLink`            | string  | not null |
| `createdAt`          | timestamp  | not null                       |
| `updatedAt`          | timestamp  | not null                       |

- Sequelize `belongsTo` `Category` association


## `Sellers`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`         | integer   | not null, foreign key |
| `categoryId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

Sequelize `belongsTo` `Category` association

## `Categories`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `categoryName`         | string   | not null, foreign key |
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

Squelize `hasMany` `Shop` association

## `CartItems`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`         | integer   | not null, foreign key |
| `productId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsTo` `User`


## `Purchases`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`         | integer   | not null, foreign key |
| `productId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |


- Sequelize `belongsToMany` `Users` through `Purchase`
- Sequelize `belongsToMany` `Products` through `Purchase`


## `Reviews`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`         | integer   | not null, foreign key |
| `productId`    | integer   | not null, foreign key|
| `rating`       | integer   | not null, foreign key|
| `reviewBody`    | varchar   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsToMany` `User` through `Review`
- Sequelize `belongsToMany` `Product` through `Review`

## `favoriteShops`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`         | integer   | not null, foreign key |
| `shopId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsToMany` `User` through `Review`
- Sequelize `belongsToMany` `Shop` through `Review`

