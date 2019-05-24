## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `watchlists`
+ `GET /api/watchlists/:watchlist_id` - get a watchlist
+ `POST /api/watchlists/` - make a watchlist
+ `PATCH /api/watchlists/:watchlist_id` - edit a watchlist
+ `DELETE /api/watchlists/:watchlist_id` - delete a watchlist

### `transactions`
+ `GET /api/transactions` - get list of transaction for current user
+ `POST /api/transactions` - create a transaction

### `companies`
+ `GET /api/companies/:watchlist_id` - get a company
+ `POST /api/companies/` - create a company
+ `PATCH /api/companies/:watchlist_id` - edit a company's info
+ `DELETE /api/companies/:watchlist_id` - delete a company

### `prices`
+ `POST /api/prices` - add price info for a date
