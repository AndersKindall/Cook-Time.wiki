# CookTime Sample State

```javascript
{
    entities: {
        recipes: {
          1: {
            id: 1,
            dishName: "Sunday Gravy",
            cookTime: "3 1/2 hours",
            description: "...",
            author: "Ali Slagle",
            yield: "6 to 8 servings"
          },
          2: {
            id: 2,
            dishName: "Anchovy-Garlic Dressing",
            cookTime: "10 minutes",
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
               recipeId: 2,
               amount: "1/2",
               ingredientName: "cup olive oil"
            },
            2: {
               id: 1, 
               recipeId: 1,
               amount: "1",
               ingredientName: "pound hot or sweet Italian sausage, or a combination"
            },
            3: {
               id: 1, 
               recipeId: 1,
               amount: "3",
               ingredientName: "basil sprigs"
            }
        },
        steps: {
            1: {
                id: 1,
                recipeId: 1,
                orderNumber: 1,
                content: "..."
            },
            2: {
                id: 2,
                recipeId: 1,
                orderNumber: 2,
                content: "..."
            },
            3: {
                id: 3,
                recipeId: 1,
                orderNumber: 3,
                content: "..."
            },
            4: {
                id: 4,
                recipeId: 1,
                orderNumber: 4,
                content: "..."
            },
            5: {
                id: 5,
                recipeId: 1,
                orderNumber: 5,
                content: "..."
            }
        },
        comments: {
            1: {
                id: 1,
                recipeId: 1,
                userId: 15,
                content: "Great recipe! I make this every Sunday and have leftovers for the week."
            },
            2: {
                id: 1,
                recipeId: 1,
                userId: 17,
                content: "I love adding oxtails in with the pork shoulder, really adds depth to the recipe"
            }
        },
        saves: {
            1: {
                id: 1,
                recipeId: 1,
                userId: 15
            },
            2: {
                id: 2,
                recipeId: 2,
                userId: 15
            },
            3: {
                id: 3,
                recipeId: 1,
                userId: 17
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