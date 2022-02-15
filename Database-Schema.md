![DB Schema](https://github.com/Josso7/the-tube/blob/main/wiki-images/database-schema.png)

## Users

| Column Name     | Datatype | Constraints      |
|---------------- |----------|------------------|
| id              | INTEGER  | PK, NOT NULL     |
| username        | VARCHAR  | NOT NULL, UNIQUE |
| email           | VARCHAR  | NOT NULL, UNIQUE |
| hashed_password | VARCHAR  | NOT NULL         |
| created_at      | DATETIME | NOT NULL         |
| updated_at      | DATETIME | NOT NULL         |

## Videos

| Column Name | Datatype  | Constraints  |
|-------------|-----------|--------------|
| id          | INTEGER   | PK, NOT NULL |
| user_id     | INTEGER   | NOT NULL, FK |
| title       | BOOLEAN   | NOT NULL     |
| description | VARCHAR   | NOT NULL     |
| video_url   | VARCHAR   | NOT NULL     |
| created_at  | DATETIME  | NOT NULL     |
| updated_at  | DATETIME  | NOT NULL     |

- `user_id` references `Users.id`

## Comments

| Column Name | Datatype  | Constraints  |
|-------------|-----------|--------------|
| id          | INTEGER   | PK, NOT NULL |
| user_id     | INTEGER   | NOT NULL, FK |
| video_id    | INTEGER   | NOT NULL, FK |
| content     | VARCHAR   | NOT NULL     |
| created_at  | DATETIME  | NOT NULL     |
| updated_at  | DATETIME  | NOT NULL     |

- `user_id` references `Users.id`
- `video_id` references `Videos.id`

## Likes

| Column Name | Datatype  | Constraints  |
|-------------|-----------|--------------|
| id          | INTEGER   | PK, NOT NULL |
| user_id     | INTEGER   | NOT NULL, FK |
| video_id    | INTEGER   | NOT NULL, FK |
| comment_id  | INTEGER   | NOT NULL, FK |
| created_at  | DATETIME  | NOT NULL     |
| updated_at  | DATETIME  | NOT NULL     |

- `user_id` references `Users.id`
- `video_id` references `Videos.id`
- `comment_id` references `Comments.id`

## Subscribers

| Column Name        | Datatype  | Constraints  |
|--------------------|-----------|--------------|
| id                 | INTEGER   | PK, NOT NULL |
| user_id            | INTEGER   | NOT NULL, FK |
| subscribed_user_id | INTEGER   | NOT NULL, FK |
| created_at         | DATETIME  | NOT NULL     |
| updated_at         | DATETIME  | NOT NULL     |

- `user_id` references `Users.id`
- `subscribed_user_id` references `Users.id`