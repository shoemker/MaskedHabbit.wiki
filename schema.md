Welcome to the Full-Stack-Project wiki!


### `Users`

|  **column name**  |**data type**  | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, unique, indexed |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, unique          |
| `e-mail`          | string        | not null, unique, indexed |
| `price_per_hour`  | float         | not null                  |
| `num_reviews`     | integer       |                           |
| `is_tasker`       | boolean       | not null                  |
| `rating`          | integer       |                           |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |


### `tasks`

| **column name**  | **data type** | **details**                        |
|------------------|---------------|--------------------------------|
| `id`             | integer       | not null, primary key          |
| `type`           | string        | not null                       |
| `description`    | text          | not null                       |
| `date`           | date          | not null                       |
| `time`           | time          | not null                       |
| `location`       | string        | not null                       |
| `vehicle_needed` | boolean       | not null                       |
| `completed`      | boolean       | not null                       |
| `user_id`        | integer       | not null, indexed, foreign key |
| `tasker_id`      | integer       | not null, indexed, foreign key |
| `created_at`     | datetime      | not null                       |
| `updated_at`     | datetime      | not null                       |


### `reviews` (maybe)

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `postive`     | boolean   | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `tasker_id`   | integer   | not null, indexed, foreign key |