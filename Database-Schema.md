Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `firstName`       | string    | not null, indexed, unique |
| `lastName`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

  
## `Pits`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `image`              | text      | not null                       |
| `hours`              | text      | not null                       |
| `numOfPits`          | integer   | not null                       |
| `cleanliness`        | text      | not null                       |
| `bench`              | boolean   | not null                       |
| `garbageCan`         | boolean   | not null                       |
| `authorId`           | integer   | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

  
## `Review`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`          | integer   | not null, indexed, foreign key |
| `pitId`           | integer   | not null, indexed, foreign key |
| `overall`         | integer   | not null, indexed, foreign key |
| `cleanliness`     | integer   | not null, indexed, foreign key |
| `location`        | integer   | not null, indexed, foreign key |
| `accuracy`        | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |
