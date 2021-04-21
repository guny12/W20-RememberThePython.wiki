# **Database Schema**
[DrawSQL Diagram](https://drawsql.app/viridis/diagrams/member-berries#)
## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName          | string   | not null     |
| lastName          | string   | not null     |
| email       | string    | not null, unique |
| username    | string    | not null, unique          |
| hashedPassword    | string    | not null                  |
| createdAt  | datetime  | not null                  |
| updatedAt  | datetime  | not null                  |

* Unique key at `email`
* Unique key at `username`
&nbsp;

## `lists`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| title     | string    | not null              |
| createdAt  | datetime  | not null              |
| updatedAt  | datetime  | not null              |

* `userId` references `users` table

## `tasks`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userId        | integer   | not null, foreign key |
| listId    | integer   | not null, foreign key |
| content       | text    | not null              |
| completed       | boolean    |               |
| startDate       | datetime    |               |
| priority       | integer    |               |
| dueDate       | datetime    |               |
| giveToUserId       | integer    | foreign key               |
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |

* `userId` references `users` table
* `giveToUserId` references `users` table
* `listId` references `lists` table
&nbsp;

## `notes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, foreign key |
| taskId    | integer   | not null, foreign key           |
| content    | text  | not null              |
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |

* `userId` references `users` table
* `taskId` references `tasks` table
