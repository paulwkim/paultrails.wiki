# users
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| first_name | string | not null |
| last_name | string | not null |
| password_digest| string | not null |
| session_token| string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

# parks
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null |
| description | text | not null |
| lat | float | not null |
| long | float | not null | 
| acreage | integer | not null |
| contact | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

# trails
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null, indexed |
| summary | text | not null |
| description | text | not null |
| difficulty | string | not null |
| length | float | not null |
| elevation_gain | integer | not null |
| route_type | string | not null |
| lat | float | not null |
| long | float | not null | 
| park_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- `park_id` references `parks`

# reviews
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| rating | integer | not null |
| activity_date | date | not null |
| review_description | text | not null |
| user_id | integer | not null, indexed |
| trail_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- `user_id` references `users`
- `trail_id` references `trails`

# photos
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| photo_date | date | not null |
| caption | string | not null |
| user_id | integer | not null, indexed |
| park_id | integer | not null, indexed |
| trail_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
- `user_id` references `users`
- `park_id` references `parks`
- `trail_id` references `trails`