# Front-End Routes

* All Pages
     * `NavBar`
        * Search Bar
        * Login/Logout link dependent on if there is an active session
        * Link to `SavedRecipes` of current `user`
* `/`
    * Front page with highlighted `recipes` in `RecipeCarousel`
* `/users/:userId`
    * Shows `user` `saves` in `SavedRecipes`
* `/recipes`
    * Shows all `recipes` in `RecipesIndex`
* `/recipes/:recipeId` 
    * Shows a `recipe` matching `recipeId` in the `RecipeShowPage`
    * All `comments` belonging to that `recipe` in a `CommentsIndex` 
    * `CommentForm` to post a new `comment`
* `/recipes/search/:query`
    * Shows `recipes` matching the `:query` wildcard

