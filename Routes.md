# GoodGames Routes

## Frontend Routes
+ `/login` - render login modal
+ `/signup` = render signup modal
+ `/directory` - view top games, search, home page
+ `/users/:userId` - user profiles
+ `/directory/game/:gameId` - view a single game
+ `/collections/:userId` - show a user's collections

---

## API Endpoints

### users
+ `GET /api/users` - returns the user information for the User Search feature (bonus)
+ `POST /api/users` - sign up 

### session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### games
+ `GET /api/games` - returns relevant games (filtered by `data`/`params`)
+ `GET /api/games/:id` - returns game

### review
+ `GET /api/games/:game_id/reviews` - returns reviews for a game
+ `POST /api/games/:game_id/reviews` - creates a review for a specific game
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### collections
+ `GET /api/collections/:id` - returns a single collection
+ `GET /api/collections` - returns a user's collections
+ `POST /api/collections` - create a collection
+ `PATCH /api/collectings/:id` - edit a collection's name
+ `DELETE /api/collections/:id` - delete a collection

### collectings
+ `POST /api/collectings` - add a game to a collection
+ `DELETE /api/collectings/:id` - remove a game from a collection


### search
+  `GET /api/search?:query_string` (bonus)

