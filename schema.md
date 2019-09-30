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
|    `price rating`    |   string  |        not null       |
|     `description`    |    text   |        not null       |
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
|   `user_id`   |  integer  |    not null, indexed  |
| `business_id` |  integer  |    not null, indexed  |
|  `created_at` |  datetime |        not null       |
|  `update_at`  |  datetime |        not null       |
* index on `user_id`
* index on `business_id`

### `Categories`

|      column name     | data type |        details        |
|:--------------------:|:---------:|:---------------------:|
|         `id`         |  integer  | not null, primary key |
|      `category`      |   string  |   not null, indexed   |
|      `create_at`     |  datetime |        not null       |
|      `update_at`     |  datetime |        not null       |
* index on `category unique: true`

### `Business_categories`

|  column name  | data type |        details        |
|:-------------:|:---------:|:---------------------:|
|      `id`     |  integer  | not null, primary key |
| `category_id` |  integer  |   not null, indexed   |
| `business_id` |  integer  |   not null, indexed   |
|  `create_at`  |  datetime |        not null       |
|  `update_at`  |  datetime |        not null       |
* index on `category_id`
* index on `business_id`
* index on `[category_id business_id] unique: true`