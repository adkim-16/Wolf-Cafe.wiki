Record 1) what parts of the system you investigated and 2) your notes/results from those investigations.

Do the following tasks:

* Launch CoffeeMaker
* Run system tests. Note any challenges or issues that you run into or any information in the acceptance scenarios that would be useful as you craft your new requirements.
* Review functionality associated with the [current CoffeeMaker requirements](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-page/onboarding/requirements-updated). Make notes on paths to pages that will be of interest and information that you might need to run a manual test.
* Review the frontend pages used for these UCs and identify key portions of the code that you may need to use, refactor, and/or can utilize as an example for your implementation.
* Review the REST API end points for the code that you trace and identify those that you may need to use, refactor, and/or utilize as an example for your implementation.
* Review the backend code that you trace and identify classes that you may need to use, refactor, and/or utilize as an example for your implementation.
* Think about the user roles that are in WolfCafe and determine which page(s) should be associated with each role.

***
# 1. System Investigation
## Components Explored
* System Tests
* Frontend Code Review
* REST API Endpoints Review
* Backend Code Review

***

# 2. Notes and Results

## 2.1 System Tests

Issues:
* Backend allows creation of Recipe with 0 ingredients
* Backend allows creation of Recipe with Ingredients of 0 amount

Useful Things:
* Test all error paths, make sure they work
* Test edge cases
* Make sure all Test information is correct (e.g. URL path)
* Make tests easy to run, as few preconditions as possible

## 2.2 Frontend Code Review

Issues:
* EditRecipe allows submission of form even if errors exist in Ingredients

Useful Things:
* We will reuse most of the frontend code, including the layout and pages
* Existing pages will be the model for future pages
    * EditRecipeComponent
    * ListRecipesComponent
    * RecipeComponent
    * InventoryComponent
    * IngredientComponent
    * MakeRecipeComponent
* Reuse listing box from EditRecipeComponent in the new Roles page
* Reuse error handling logic for customer orders

## 2.3 REST API Endpoints Review

Issues:
* None

Useful Things:
* Don't use name to index in URI path, use id instead

## 2.4 Backend Code Review

Issues:
* Backend allows creation of Recipe with 0 ingredients
* Backend allows creation of Recipe with Ingredients of 0 amount

Useful Things:
* Make sure to cover all error paths

***

# 3. WolfCafe

There will be 3 main user roles in WolfCafe, administrator, staff, and customer.

The pages associated with each role are as follows,

Administrator:
- Create/Edit/Delete Staff and Customers
- Tax Rate

Customer:
- Customer Orders
- Customer Order Pickup

Staff:
- Inventory
- Recipes
- Ingredients
- View and Fulfill Orders