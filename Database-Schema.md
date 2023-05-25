 # **Schema Diagram**

![db schema medium clone](https://github.com/isaiahxs/well-done-group-project/assets/106289871/43b1e5df-c6d8-496f-aeb8-1620d07682b0)
 

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| first_name  | string    | not null                 |
| last_name   | string    | not null                 |
| username    | string    | not null, unique         |
| email       | string    | not null, unique |
| password      | string    | not null |
| profile_image | string    |                |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `stories`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| authorId    | integer   | not null, foreign key |
|  title      | string    | not null              |
| content     | string    | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `authorId` references `users` table

## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userId        | integer   | not null, foreign key |
| storyId       | integer   | not null, foreign key |
| content       | string    | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `storyId` references `story` table

## `claps`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null,  foreign key         |
| storyId       | integer   | not null, foreign key          |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `storyId` references `stories` table
* `commentId` references `comments` table
* NOTE: users can leave _multiple_ claps on a singular story!

## `followers`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id     | integer   | not null, primary key |
| followerId       | integer   | not null, foreign key |
| authorId       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |

* `followerId` references `users` table
* `authorId` references `users` table

## `story images`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id     | integer   | not null, primary key |
| url        | string   | not null |
| position      | integer  | not null |
| storyId       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `storyId` references `story` table

## `tags`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| type          | text   | not null|
| created_at    | datetime  | not null              |

## `storyTags`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| tagId         | integer   | not null, foreign key |
| storyId       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |

* `storyId` references `story` table
* `tagId` references `tag` table