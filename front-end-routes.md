# Front-End Routes

* All pages have `NavBar` at the top with search bar, logout link and link to `SavedRecipes`
* `/` - front page with highlighted `recipes` in a `RecipeSlider`
* `/users/:userId` - shows `users` `saves` in `SavedRecipes`
* `/recipes` - shows all `recipes` in `RecipesIndex`
* `/recipes/:recipeId` - shows a `recipe` matching `recipeId` in the  `RecipeShowPage`, as well as all `comments` belonging to that `recipe` in a `CommentsIndex` as well as a `CommentForm` to post a new `comment` 
