# Users

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | varchar   | not null, unique      |
| email           | varchar   | not null, unique      |
| hashedPassword  | bytea     | not null              |


# Notes

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| name        | varchar      | not null, unique      |
| content     | text         |                       |
| userId      | integer      | not null, foreign key |
| notebookId  | integer      | foreign key           |


# Notebooks

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | varchar   | not null              |
| userId      | integer   | not null, foreign key |


# Tags

| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| name        | varchar    | not null              |
| userId      | integer    | not null, foreign key |


# NoteTags

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| noteId      | integer   | not null, foreign key |
| tagId       | integer   | not null, foreign key |

