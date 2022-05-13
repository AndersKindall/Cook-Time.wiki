# Back-End Routes

## `users`
* `POST /api/users` - sign up

## `comments`
* `POST /api/comments` - creates a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment

## `recipes`
* `GET /api/recipes/:id` - returns a recipe and its comments
* `GET /api/recipes` - shows all recipes
* `GET /api/recipes/search` - shows all recipes matching search

## `saves` 
* `POST /api/saves` - saves a recipe
* `DELETE /api/saves/:id` - deletes a save

## `session`
* `POST /api/session` - login a user
* `DELETE /api/session` - logout a user
