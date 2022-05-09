# CookTime Sample State

```javascript
{
    entities: {
        recipes: {
          1: {
            id: 1,
            dish_name: "Sunday Gravy",
            cook_time: "3 1/2 hours",
            description: "...",
            author: "Ali Slagle",
            yield: "6 to 8 servings"
          },
          2: {
            id: 2,
            dish_name: "Anchovy-Garlic Dressing",
            cook_time: "10 minutes",
            description: "...",
            author: "Gabrielle Hamilton",
            yield: "3 cups"
          }
        },
        users: {
          15: {
            id: 15,
            username: "akindall",    
            email: "anders@gmail.com"   
          },
          17: {
            id: 17,
            username: "epopejoy",
            email: "ellen@yahoo.com"
          }
        },
        ingredients: {
            1: {
               id: 1, 
               recipe_id: 2,
               amount: "1/2 cup",
               ingredient_name: "olive oil"
            },
            2: {
               id: 1, 
               recipe_id: 1,
               amount: "1 pound",
               ingredient_name: "hot or sweet Italian sausage, or a combination"
            },
            3: {
               id: 1, 
               recipe_id: 1,
               amount: "3",
               ingredient_name: "basil sprigs"
            }
        },
        steps: {
            1: {
                id: 1,
                recipe_id: 1,
                order_number: 1,
                content: "..."
            },
            2: {
                id: 2,
                recipe_id: 1,
                order_number: 2,
                content: "..."
            },
            3: {
                id: 3,
                recipe_id: 1,
                order_number: 3,
                content: "..."
            },
            4: {
                id: 4,
                recipe_id: 1,
                order_number: 4,
                content: "..."
            },
            5: {
                id: 5,
                recipe_id: 1,
                order_number: 5,
                content: "..."
            }
        },
        comments: {
            1: {
                id: 1,
                recipe_id: 1,
                user_id: 15,
                content: "Great recipe! I make this every Sunday and have leftovers for the week."
            },
            2: {
                id: 1,
                recipe_id: 1,
                user_id: 17,
                content: "I love adding oxtails in with the pork shoulder, really adds depth to the recipe"
            }
        },
        saves: {
            1: {
                id: 1,
                recipe_id: 1,
                user_id: 15
            },
            2: {
                id: 2,
                recipe_id: 2,
                user_id: 15
            },
            3: {
                id: 3,
                recipe_id: 1,
                user_id: 17
            }
        }
      },
      ui: {
        modal: true/false
      },
      errors: {
        login: ["Invalid username or password"],
        recipeError: ["Recipe does not exist"],
      },
      session: { currentUser: 2 }
}