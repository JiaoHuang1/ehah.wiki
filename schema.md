### Database Schema
### `User`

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

### `Business`

|  column name  | data type |          details          |
|:-------------:|:---------:|:-------------------------:|
|      `id`     |  integer  |   not null, primary key   |
|`business_name`|   string  |     not null, indexed     |
|   `category`  |   array   |          not null         |
|   `address`   |   string  |                           |
|     `city`    |   string  |     not null, indexed     |
|    `state`    |   string  |                           |
|     `zip`     |   string  |                           |
|   `website`   |   string  |                           |
|    `hours`    |   string  |                           |
|  `created_at` |  datetime |          not null         |
|  `update_at`  |  datetime |          not null         |
* index on `business_name`
* index on `[business_name address city state zip], unique: true` 
* index on `city`

### `Comment`

|  column name  | data type |        details        |
|:-------------:|:---------:|:---------------------:|
|      `id`     |  integer  | not null, primary key |
|    `rating`   |  integer  |        not null       |
|     `body`    |    text   |        not null       |
|   `img_url`   |   string  |                       |
|   `pricing`   |  integer  |        not null       |
|   `user_id`   |  integer  |        not null       |
| `business_id` |  integer  |        not null       |
|  `created_at` |  datetime |        not null       |
|  `update_at`  |  datetime |        not null       |


