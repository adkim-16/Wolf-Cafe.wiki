# Preconditions
- User selected the Edit recipe option from the menu
- User has the Staff role

# Main Flow
1. User will be shown a list of all recipes
2. User will select edit on a recipe
3. After selecting edit, a form will be pre-filled with existing values
4. The user can edit the price and ingredient values
5. After editing, the user returns to the recipe list

# Alternative Flows
- [Cannot Edit] If the recipe is deleted by a concurrent user. Error is printed
- [Invalid Price] The price must be a positive number, otherwise an error is printed
- [No Ingredients] A recipe must have at least one ingredient, otherwise an error is printed