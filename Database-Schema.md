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

- unique index on `firstName`
- unique index on `lastName`
- unique index on `email`
- Sequelize `hasMany` `Chirps` association
- Sequelize `hasMany` `Likes` association
- Sequelize `belongsToMany` `Chirps` through `Likes` as `LikedChirps` association
  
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

- `authorId` references `Users` table
- index on `authorId`
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Likes` association
- Sequelize `belongsToMany` `Users` through `Likes` as `LikedUsers` association
  
## `Review`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`          | integer   | not null, indexed, foreign key |
| `chirpId`         | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- `chirpId` references `Chirps` table
- unique index on `[chirpId, userId]`
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Chirps` association

> unique index on `[chirpId, userId]` will only not allow a chirp to be liked by
the same user more than once.

> We don't need a separate index for `chirpId` or `userId` because the index
on `[chirpId, userId]` adds it for us.
