# Preconditions
- User selected the Delete recipe option from the menu
- User has the staff role

# Main Flow
1. The user is shown a list of all recipes
2. The user clicks the option to delete the recipe
3. The recipe is deleted from the list

# Alternative Flows
- [Cannot Delete] An already deleted recipe cannot be deleted again. This scenario can happen when a recipe is deleted by a concurrent user. An error is printed.