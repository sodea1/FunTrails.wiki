# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - show specific user's information
+ `PATCH /api/users/:id` - edit specific user's information

### `session`
+ `POST /api/session` - log in - displays homefeed
+ `DELETE /api/session` - log out

### `trails`
+ `GET /api/trails` - returns relevant trails (filtered by `data`/`params`)
+ `GET /api/trails/:id` - returns trail

### `parks`
+ `GET /api/parks` - returns relevant trails (filtered by `data`/`params`)
+ `GET /api/parks/:id` - returns trail