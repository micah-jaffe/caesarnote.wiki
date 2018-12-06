# Database Schema

## `users`

| column name        | data type     | details                     |
| -------------------|:-------------:| ----------------------------|
| id                 | integer       | not null, primary key       |
| username           | string        | not null, indexed, unique   |
| email              | string        | not null, indexed, unique   |
| password_digest    | string        | not null                    |
| session_token      | string        | not null, indexed, unique   |
| created_at         | datetime      | not null                    |
| updated_at         | datetime      | not null                    |

## `notebooks`

| column name        | data type     | details                     |
| -------------------|:-------------:| ----------------------------|
| id                 | integer       | not null, primary key       |
| name               | string        | not null, indexed, unique   |
| created_at         | datetime      | not null                    |
| updated_at         | datetime      | not null                    |
| user_id            | integer       | not null, foreign key       |
* `user_id` references `users` table

## `notes`

| column name        | data type     | details                     |
| -------------------|:-------------:| ----------------------------|
| id                 | integer       | not null, primary key       |
| title              | string        | indexed, default: 'Untitled |
| created_at         | datetime      | not null                    |
| updated_at         | datetime      | not null                    |
| notebook_id        | integer       | not null, foreign key       |
* `notebook_id` references `notebooks` table. All notes must belong to a notebook. `user_id` can be recovered via `notebook`.