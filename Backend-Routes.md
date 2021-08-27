## HTML
+ `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
+ `GET /api/users` - returns the user information of displayed listings 
+ `POST /api/users` - sign up
### `session`
+ `POST /api/session` - login
+ `DELETE /api/session` - logout
### `listings`
+ `GET /api/listings` - returns relevant listings (filtered by `data/params`)
+ `GET /api/listings/:id` - returns listing
+ `POST /api/listings` - creates a listing
+ `PATCH /api/listings/:id` - edit a listing
+ `DELETE /api/listings/:id` - remove a listing
### `messages`
+ `GET /api/listings` - returns relevant messages 
### `comments`
### `favorites`

