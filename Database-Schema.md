# **Database Schema**
[DrawSQL Diagram](https://drawsql.app/viridis/diagrams/member-berries#)
## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName          | varchar(50)   | not null     |
| lastName          | varchar(50)| not null     |
| email       | varchar(75)| not null, unique |
| username    | varchar(50)| not null, unique          |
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
| title     | varchar(100) | not null              |
| createdAt  | datetime  | not null              |
| updatedAt  | datetime  | not null              |

* `userId` references `users` table (Many-to-one)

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
| createdAt    | datetime  | not null              |
| updatedAt    | datetime  | not null              |

* `userId` references `users` table (Many-to-one)
* `listId` references `lists` table (Many-to-one)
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

* `userId` references `users` table (Many-to-one)
* `taskId` references `tasks` table (Many-to-one)
&nbsp;

## `giveToUsers`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, foreign key |
| taskId    | integer   | not null, foreign key           |

* `userId` references `users` table (Many-to-one)
* `taskId` references `tasks` table (Many-to-one)
