### Database Schema
### `Users`

|    column name    | data type |          details          |
|:-----------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |   not null, primary key   |
|    `username`     |   string  | not null, indexed, unique |
|      `email`      |   string  | not null, indexed, unique |
| `password_digest` |   string  |          not null         |
|  `session_token`  |   string  | not null, indexed, unique |
|    `created_at`   |  datetime |          not null         |
|    `update_at`    |  datetime |          not null         |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `Businesses`

|      column name     | data type |        details        |
|:--------------------:|:---------:|:---------------------:|
|         `id`         |  integer  | not null, primary key |
|        `name`        |  integer  |   not null, indexed   |
|       `address`      |   string  |        not null       |
|      `latitude`      |   float   |        not null       |
|      `longitude`     |   float   |        not null       |
|       `img_url`      |   string  |        not null       |
|       `pricing`      |  integer  |        not null       |
|  `weekday_open_hour` |    time   |                       |
| `weekday_close_hour` |    time   |                       |
|  `weekend_open_hour` |    time   |                       |
| `weekend_close_hour` |    time   |                       |
|       `website`      |   string  |                       |
|      `create_at`     |  datetime |        not null       |
|      `update_at`     |  datetime |        not null       |
* index on `name`
* index on `[business_name latitude longitude], unique: true` 
* index on `[latitude longitude]`

### `Comments`

|  column name  | data type |        details        |
|:-------------:|:---------:|:---------------------:|
|      `id`     |  integer  | not null, primary key |
|    `rating`   |  integer  |        not null       |
|     `body`    |    text   |        not null       |
|   `user_id`   |  integer  |        not null       |
| `business_id` |  integer  |        not null       |
|  `created_at` |  datetime |        not null       |
|  `update_at`  |  datetime |        not null       |

### `Categories`

|      column name     | data type |        details        |
|:--------------------:|:---------:|:---------------------:|
|         `id`         |  integer  | not null, primary key |
|      `category`      |   string  |   not null, indexed   |
* index on `category`