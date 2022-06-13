# Postgres Database Schema

## Users

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null,primary key      |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| follows         | integer   |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


## Pins 

| Column Name | Data Type | Details              |
|-------------|-----------|----------------------|
| id          | integer   | not null,primary key |
| image_url   | string    | not null             |
| image_key   | string    |                      |
| description | text      | not null             |
| link_url    | string    | not null             |
| creator_id  | integer   | not null             |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not null             |

## Boards

| Column Name | Data Type | Details              |
|-------------|-----------|----------------------|
| id          | integer   | not null,primary key |
| name        | string    | not null             |
| description | string    |                      |
| creator_id  | integer   | not null             |
| pin_ids     | integer   |                      |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not null             |