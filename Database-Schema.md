# Database Schema
![](https://github.com/anthonym313/Vidcloud-A-SoundCloud-Clone/blob/main/database%20scheme%20vid%20cloud%202nd%20draft.png?raw=true)
### `users`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userName       | string    | not null, unique          |
| email          | string    | not null, unique          |
| profilePic     | string    | not null,                 |
| hashedPassword | string    | not null                  |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |

### `videos`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userId         | integer   | not null, foreign key     |
| title          | string    | not null,                 |
| url            | string    | not null                  |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |
* `userId` references `users` table

### `comments`
|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userId         | integer   | not null, foreign key     |
| vidId          | integer   | not null, foreign key     |
| body           | string    | not null                  |
| created_at     | timestamp | not null                  |
| updated-at     | timestamp | not null                  |
* `userId` references `users` table
* `vidId` references `videos` table