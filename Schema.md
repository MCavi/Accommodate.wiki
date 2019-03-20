# Database Schema

## `Users`
|column name|data type|details|
|-----------|---------|-------|
|`id`         |integer  |not null, primary key|
|`email`      |string   |not null, indexed|
|`first_name` |string   |not null|
|`last_name`  |string   |not null|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `email, unique: true`
* index on `session_token, unique: true`


## `Homes`
|column name|data type|details|
|-----------|---------|-------|
|`id`       |integer  |not null, primary key|
|`host_id` |integer |not null, foreign_key|
|`location`|string |not null|
|`rate`|integer|not null|
|`availability`| ??? | not null |
|`capacity`|integer|not null|
|`num_bedroom`|integer||
|`num_bed`|integer||
|`num_bathroom`|integer||
|`amenities `|text||
|`description`|text||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `host_id, presence: true`


## `Bookings`
|column name|data type|details|
|-----------|---------|-------|
| `id`       | integer  | not null, primary key |
| `home_id` | integer | not null |
| `booker_id` ? | integer | not null |
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* add index on `home_id, presence: true`
* add index on `booker_id, presence: true`


## `Comments`
|column name|data type|details|
|-----------|---------|-------|
|`id`       |integer  |not null, primary key|
|`author_id`|integer |not null, foreign_key|
|`home_id` |integer| not null, foreign_key|
|`title` ? |string ? | ??? |
|`body` ? |body ? | ??? |
|`rating` ? |integer ? | ??? |
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `author_id, presence: true`
* index on `home_id, presence: true`

