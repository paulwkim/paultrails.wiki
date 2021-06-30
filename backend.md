# API Endpoints
## `session`
- `POST /api/session` - logs in a user
- `DELETE /api/session` - logs a user out

## `users`
- `GET /api/users/:id` - returns user profile page information
- `POST /api/users` - creates a new user
- `PATCH /api/users` - edits a user

## `parks`
- `GET /api/parks/:id` - returns park information page

## `trails`
- `GET /api/trails/:id` - returns trail information page
- `GET /api/parks/:park_id/trails` - returns trails information belonging to a given park

## `reviews`
- `GET /api/users/:user_id/reviews` - returns reviews associated with a user
- `GET /api/trails/:trail_id/reviews` - returns reviews associated with a trail for a trail page
- `POST /api/reviews` - creates a new review
- `PATCH /api/reviews/:id` - edits a review
- `DELETE /api/reviews/:id` - deletes a review

## `photos`
- `GET /api/users/:user_id/photos` - returns photos associated with a user
- `GET /api/trails/:trail_id/photos` - returns photos associated with a trail for a trail page
- `CREATE /api/photos` - create photos