# Front-End Routes

* All pages have `NavBar` at the top with search bar, logout link and link to `SavedRecipes`
* `/` - front page, shows front recipe page(splash), slider bar of `recipes`, `RecipeSlider`
* `/users/:userId` - shows `users` `saves`, `SavedRecipes`
* `/recipes` - shows all `recipes`, `RecipesIndex`
* `/recipes/:recipeId` - shows a `recipe` matching `recipeId`, `RecipeShowPage`, as well as all `comments` belonging to that `recipe` in a `CommentsIndex` as well as a `CommentForm` to post a new `comment` 
