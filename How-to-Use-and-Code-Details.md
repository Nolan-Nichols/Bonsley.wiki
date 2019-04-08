![Recipe Form Uploader Demo](https://github.com/Nolan-Nichols/Bonsley/blob/master/img/Recipe%20Upload%20Form%20Example.png)


Usability is fairly straightforward, however since the site isn't completed, you'll have to navigate it at your own risk. Don't mind the lack of "prettiness" as this is just a demo for now :)

When a user navigates to the create recipe page, form input is shown:

[Recipe Name]

Name of the recipe. This doesn't have to be unique since there will most likely be several recipes for Macaroni and Cheese

[Prep Time]

The amount of time that it takes to prepare a meal, excluding the actual cooking time

[Cook Time]

The amount of time that it takes to actually cook the recipe dish

Note that the total estimated time to prepare and cook a meal can be displayed on a recipe profile page :)

[Recipe Ingredients]

A user must have at least one recipe step, otherwise how the heck will we know what goes into the recipe?!!
This area is dynamically incremented using JavaScript. An ingredient is composed of an ingredient quantity (the amount of ingredient being used), ingredient unit of measurement, and an ingredient name.

For example, an ingredient would look something like: 5 cups dry pasta

[Recipe Steps]

An author of a recipe must also must include at least one step instruction as to provide some sort of direction to a user. Ex: "Add two eggs to the flower and stir for five minutes."

Our PHP stores each step with a corresponding step number incremented in a loop. So if an author adds three instructions, the first step would be considered step number 0.

[Add Delicious Images]

This takes a multipart form input array from the HTML and allows a user to add some images. They are then displayed to the recipe author.

Once the form is filled out, it is then sent via AJAX to a php form validator. PHP then/will validate the form data, create a new image directory using md5 and microtime (unique directory name), upload the images to that directory, while adding the recipe data to the database.

Note that form validation is far from being completed (both PHP and JavaScript validation). The image uploader needs to be fixed.

  