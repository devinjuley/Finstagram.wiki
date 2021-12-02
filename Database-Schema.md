# Database Schema


### Users Table
| column name | column type | constraints                        |
|-------------|-------------|------------------------------------|
| id          | int         | PK                                 |
| first_name    | varchar(50)  | not null         |
| last_name     | varchar(50)  | not null         |
| handle        | varchar(100) | not null, unique |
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