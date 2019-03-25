# Database Schema

## `Users`
|column name|data type|details|
|-----------|---------|-------|
|`id`         |integer  |not null, primary key|
|`email`      |string   |not null, indexed, unique|
|`first_name` |string   |not null|
|`last_name`  |string   |not null|
|`profile_thumb| string | not null |
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|


## `Listings`
|column name|data type|details|
|-----------|---------|-------|
|`id`       |integer  |not null, primary key|
|`host_id` |integer |not null, indexed, foreign_key|
|`pictures`| ???? | |
|`title` | string | not null |
|`address` | text | not null, indexed |
| lat | float | not null, indexed |
| long | float | not null, indexed |
|`rate`|integer|not null|
|`capacity`|integer|not null|
|`num_bedroom`|integer| not null|
|`num_bed`|integer| not null |
|`num_bathroom`|integer| not null|
|`amenities `|text|not null|
|`description`|text|not null|
|`created_at`| datetime |not null|
|`updated_at`| datetime |not null|
* `host_id` references `users`


## `Bookings`
|column name|data type|details|
|-----------|---------|-------|
| `id`       | integer  | not null, primary key |
| `listing_id` | integer | not null, indexed, foreign key |
| `renter_id` ? | integer | not null, indexed, foreign key |
| `start_date` | datetime | not null |
| `end_date` | datetime | not null |
|`created_at`|datetime| not null |
|`updated_at`|datetime| not null |
* `listing_id` references `listings`
* `renter_id` references `users`


## `Reviews`
|column name|data type|details|
|-----------|---------|-------|
|`id`       |integer  |not null, indexed, primary key|
|`author_id`|integer |not null, indexed, foreign_key|
|`listing_id` |integer| not null, indexed, foreign_key|
|`body` | body | not null |
|`rating` | integer| not null |
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `author_id` references `users`
* `listing_id` references `listings`
* index on `[:author_id, :listing_id], unique: true


