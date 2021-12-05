# Database Schema

![](https://github.com/devinjuley/Finstagram/blob/main/instagram_clone.png)

### Users Table
| column name | column type | constraints                        |
|-------------|-------------|------------------------------------|
| id          | int         | PK                                 |
| first_name    | varchar(50)  | not null         |
| last_name     | varchar(50)  | not null         |
| username        | varchar(100) | not null, unique |
| email         | varchar(100) | not null, unique |
| profile_image_url | varchar  |                  |
| created_at    | date_time    |                  |
| updated_at    | date_time    |                  |


### Posts Table
| column name | column type | constraints                        |
|-------------|-------------|------------------------------------|
| id          | int         | PK                                 |
| user_id     | int         | FK (references users.id), not null |
| content     | varchar     |                                    |
| created_at  | date_time   |                                    |
| updated_at  | date_time   |                                    |


### Images Table
| column name | column type | constraints                        |
|-------------|-------------|------------------------------------|
| id          | int         | PK                                 |
| user_id     | int         | FK (references users.id), not null |
| post_id     | int         | FK (references posts.id), not null |
| image_url   | varchar     | not null                           |
| created_at  | date_time   |                                    |
| updated_at  | date_time   |                                    |


### Follows table
| column name | column type | constraints                        |
|-------------|-------------|------------------------------------|
| id          | int         | PK                                 |
| user_id     | int         | FK (references users.id), not null |
| follows_user_id | int         | FK (references users.id), not null |
| created_at  | date_time   |                                    |
| updated_at  | date_time   |                                    |


### Comments Table
| column name | column type | constraints                        |
|-------------|-------------|------------------------------------|
| id          | int         | PK                                 |
| user_id     | int         | FK (references users.id), not null |
| post_id     | int         | FK (references posts.id), not null |
| content     | varchar     | not null                           |
| created_at  | date_time   |                                    |
| updated_at  | date_time   |                                    |


