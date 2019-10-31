## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns user info of favorite breweries and for user search
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `POST /api/session` - log out

### `breweries`
* `GET /api/breweries` - returns relevant breweries
* `GET /api/breweries/:id` - return story
* `POST /api/breweries` - creates brewery
* `PATCH /api/breweries/:id` - updates brewery
* `DELETE /api/breweries/:id` - removes brewery

### `favorites`
* `POST /api/breweries/:brewery_id/favorites` - favorites a brewery
* `DELETE /api/breweries/:brewery_id/favorites` - removes a favorite