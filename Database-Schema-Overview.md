![Bonsley Database Schema](https://github.com/Nolan-Nichols/Bonsley/blob/master/img/Schema.png)


So far, this is what the database looks like. Nothing fancy and I'm sure that there are so many better ways of engineering it better. But for now, what you see is what you get.

Tables

[recipe]
The heart of the database!

     id: Auto increments and acts as the unique identifier for an individual recipe
     author_id: Only logged in users can create new recipes and each recipe will have an owner
     name: The recipe name
     prep_time: Estimated time that it takes to prepare a dish prior to cooking
     cook_time: Estimated time that it takes to actually cook the recipe dish
     creation_date: Time and date that the recipe was created

[recipe_ingredients]
A table linking recipe and its ingredients together using a recipe's id an an ingredient id
 
     id: Auto increment
     recipe_id: Stores the recipe id
     ingredient_id: Stores the ingredient id 
     qty: the ingredient quantity needed for the recipe
     unit: the unit measurement type for an ingredient needed for the recipe

[ingredient]
Ingredient data
  
     id: Unique identifier for an ingredient
     name: Ingredient name

[instructions]
Instructions for a recipe
  
     id: Auto increment
     recipe_id: The unique recipe id
     step_number: Provides a way to show sequential steps on how to prepare a recipe and its ingredients
     instruction: The actual instructions on how to prepare a dish

[users]

Probably not worth explaining, have a look at the image above!
