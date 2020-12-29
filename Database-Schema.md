Schema for PostgresQL using Sequelize ORM

## `Diagram`

![Untitled](https://user-images.githubusercontent.com/67714242/103303497-1a6a4a80-49d4-11eb-9a2b-f121d45839f8.png)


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
| `location`           | string    | not null                       |
| `image`              | string    | not null                       |
| `hours`              | string    | not null                       |
| `numOfPits`          | integer   | not null                       |
| `cleanliness`        | integer   | not null                       |
| `bench`              | boolean   | not null                       |
| `garbageCan`         | boolean   | not null                       |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

  
## `Reviews`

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
