 # **Schema Diagram**

![db schema medium clone]
![Screen Shot 2023-05-23 at 6 56 16 PM](https://github.com/isaiahxs/well-done-group-project/assets/106289871/96900937-ec34-4a2f-b587-7156414d9bdf)
 

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| userId     | integer   | not null, primary key     |
| first_name  | string    | not null                 |
| last_name   | string    | not null                 |
| username    | string    | not null, unique         |
| email       | string    | not null, unique |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `stories`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| storyId     | integer   | not null, primary key |
| content     | string    | not null              |
| authorId    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `authorId` references `users` table

## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| commentId     | integer   | not null, primary key |
| content       | string    | not null              |
| userId        | integer   | not null, foreign key |
| storyId       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `storyId` references `story` table

## `claps`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| clapId        | integer   | not null, primary key          |
| userId        | integer   | not null,  foreign key         |
| storyId       | integer   | not null, foreign key          |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `storyId` references `stories` table
* `commentId` references `comments` table
* NOTE: users can leave _multiple_ claps on a singular story!

## `story images`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| commentId     | integer   | not null, primary key |
| content       | string    | not null              |
| url        | string   | not null |
| position      | integer  | not null |
| storyId       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `storyId` references `story` table