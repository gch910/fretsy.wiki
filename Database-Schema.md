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

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Reviews` association
- Sequelize `hasMany` `` association
- Sequelize `hasMany` `Ratings` association

## `Products`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string(100)    | not null                       |
| `description`               | string(500)    | not null                       |
| `price`              | int(50)  | not null |
| `rating`            | int  | not null |
| `amtLeft`            | int  | not null |
| `availability`            | boolean | not null |
| `imgLink`            | string  | not null |
| `createdAt`          | timestamp  | not null                       |
| `updatedAt`          | timestamp  | not null                       |

- Sequelize `belongsTo` `Category` association


## `visitedRestaurants`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsToMany` `Users` through `visitedRestaurants`
- Sequelize `belongsToMany` `Restaurants` through `visitedRestaurants`

## `wantToVisit`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsToMany` `Users` through `wantToVisit`
- Sequelize `belongsToMany` `Restaurants` through `wantToVisit`

## `Comments`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `comment`          | string(280)   | not null         |
| `userId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsTo` `Users`
- Sequelize `belongsTo` `Restaurants`

## `Ratings`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `rating`              | integer  | not null        |
| `userId`         | integer   | not null, foreign key |
| `restaurantId`    | integer   | not null, foreign key|
| `createdAt`       | timestamp  | not null                  |
| `updatedAt`       | timestamp  | not null                  |

- Sequelize `belongsTo` `Users`
- Sequelize `belongsTo` `Restaurants`