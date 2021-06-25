# users
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| email | string | not null |
| first_name | string | not null |
| last_name | string | not null |
| password_digest| string | not null |
| session_token| string | not null |

# parks
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null |
| description | string | not null |

# hikes
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null |
| description | string | not null |