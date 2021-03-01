# Schema

[[Resume_Builder.png]]

## `Users`

| column name      | data type | details                   |
| :--------------- | :-------: | :------------------------ |
| `id`             |  integer  | not null, primary key     |
| `username`       |  string   | not null, indexed, unique |
| `email`          |  string   | not null, indexed, unique |
| `hashedPassword` |  string   | not null                  |
| `createdAt`      | datetime  | not null                  |
| `updatedAt`      | datetime  | not null                  |

## `Micro_Stories`

| column name    | data type | details               |
| :------------- | :-------: | :-------------------- |
| `id`           |  integer  | not null, primary key |
| `name`         |  string   | not null              |
| `description`  |   text    | not null              |
| `ingredients`  |   text    | not null              |
| `instructions` |   text    | not null              |
| `author`       |  string   | not null              |
| `createdAt`    | datetime  | not null              |
| `updatedAt`    | datetime  | not null              |


## `Micro_Formats`

| column name | data type | details                        |
| :---------- | :-------: | :----------------------------- |
| `id`        |  integer  | not null, primary key          |
| `userId`    |  integer  | not null, indexed, foreign key |
| `name`      |  string   | not null, indexed, foreign key |
| `createdAt` | datetime  | not null                       |
| `updatedAt` | datetime  | not null                       |

- `userId` references `Users` table`
- Sequelize `belongsToMany` `Recipes` through `CupboardRecipes` as `savedCupboards` association

## `User_Subscriptions` (Join Table)

| column name  | data type | details                 |
| :----------- | :-------: | :---------------------- |
| `id`         |  integer  | not null, primary key   |
| `userId` |  integer  | not null, foreign key   |
| `followerId`   |  integer  | not null, foreign key   |

## `Ratings`

| column name  | data type | details                |
| :----------- | :-------: | :--------------------- |
| `id`         |  integer  | not null, primary key  |
| `userId`     |  integer  | not null, foreign key  |
| `content`    |   text    |                        |
| `starRating` |  integer  | not null, min 1, max 5 |
| `recipeId`   |  integer  | not null, foreign key |
| `createdAt`  | datetime  | not null               |
| `updatedAt`  | datetime  | not null               |

- `content` is allowed to be null so users can add star ratings without reviews
- `starRating` is required for any `Rating`
- Sequelize `belongsTo` `Recipes`
- Sequelize `belongsTo` `Users` 