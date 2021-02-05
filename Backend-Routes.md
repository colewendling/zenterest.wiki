## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - users index
* `GET /api/users/:id` - show user's profile
* `POST /api/users` - create user
### `follows`
* `POST /api/follows` - create follow
* `DELETE /api/follows` - destroy follow
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `pins`
* `GET /api/pins` - pins index
* `GET /api/pins/:id` - show pin
* `POST /api/pins` - create pin
* `PATCH /api/pins/:id` - update pin
* `DELETE /api/pins/:id` - delete pin
### `boards`
* `GET /api/boards` - board index
* `GET /api/boards/:id` - show board
* `POST /api/boards` - create board
* `PATCH /api/boards/:id` - update board
* `DELETE /api/boards/:id` - delete board