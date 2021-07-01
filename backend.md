# HTML
`GET /StaticPagesController#root` - renders root html

# API Endpoints
## `session`
- `POST /api/session` - logs a user in
- `DELETE /api/session` - logs a user out

## `users`
- `GET /api/users/:id` - returns user data for profile page
- `POST /api/users` - signs up a new user
- `PATCH /api/users/:id` - edits existing user data for profile page

## `parks`
- `GET /api/parks/:id` - returns data for park page

## `trails`
- `GET /api/trails/:id` - returns data for trail page 
- `GET /api/parks/:park_id/trails` - returns data for trails belonging to a given park

## `reviews`
- `GET /api/users/:user_id/reviews` - returns reviews associated with a user for profile page
- `GET /api/trails/:trail_id/reviews` - returns reviews associated with a trail for trail page
- `POST /api/reviews` - creates a new review
- `PATCH /api/reviews/:id` - edits a review
- `DELETE /api/reviews/:id` - deletes a review

## `photos`
- `GET /api/users/:user_id/photos` - returns photos associated with a user for profile page
- `GET /api/trails/:trail_id/photos` - returns photos associated with a trail for trail page
- `POST /api/photos` - create photos