# Users # 

| **Column Name**   | **Data Type** | **Details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null, indexed         |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |


# Events # 

| ** Column Name*    | **Data Type** | ** Description **                      |
|--------------------|---------------|----------------------------------------|
| `id`               | integer       | not null, indexed, primary key         |
| `host_id`          | integer       | not null, indexed, unique, foreign key |
| `category_id`      | integer       | not null, indexed, foreign key         |
| `event_capacity`   | integer       | not null                               |
| `event_title`      | string        | not null, unique                       |
| `event_body`       | text          | not null                               |
| `location`         | string        | not null                               |
| `event_start_date` | date          | not null                               |
| `event_end_date`   | date          | not null                               |
| `event_start_time` | time          | not null                               |
| `event_end_time`   | time          | not null                               |
| `created_at`       | datetime      | not null                               |
| `updated_at`       | datetime      | not null                               |

# Registration # 

| ** Column Name ** | ** Data Type **  | ** Description **               |
|-------------------|------------------|---------------------------------|
| `id`              | integer          | not null, indexed, primary key  |
| `user_id`         | integer          | not null, indexed, foreign key  |
| `event_id`        | integer          | not null, indexed, foreign key  |
| `created_at`      | datetime         | not null                        |
| `uploaded_at`     | datetime         | not null                        |

# likes # 

| ** Column Name ** | ** Data Type **  | ** Description **               |
|-------------------|------------------|---------------------------------|
| `id`              | integer          | not null, indexed, primary key  |
| `user_id`         | integer          | not null, indexed, foreign key  |
| `event id`        | integer          | not null, indexed, foreign key  |
| `created_at`      | datetime         | not null                        |
| `uploaded_at`     | datetime         | not null                        |


# Categories # 

| ** Column Name **  | ** Data Type ** | ** Description **     |
|--------------------|-----------------|-----------------------|
| `id`               | integer         | not null, primary key |
| `category`         | string          | not null              |

