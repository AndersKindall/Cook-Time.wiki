# Back-End Routes

## `users`
* `POST /api/users` - sign up

## `comments`
* `POST /api/comments` - creates a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment

## `recipes`
* `GET /api/recipes/:id` - returns a recipe
* `GET /api/recipes` - shows all recipes

## `saves` 
* `POST /api/saves` - saves a recipe
* `DELETE /api/saves/:id` - deletes a save

No routes needed for login and logout, modal screen will show on screen when logged out user attempts to access a recipe or recipe box. 