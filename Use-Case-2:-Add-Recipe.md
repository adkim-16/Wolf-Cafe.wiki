# Preconditions
- User selects the Add Recipe option from the menu
- User has the Staff role

# Main Flow
1. A user selects the options to add a recipe
2. The user enters the name, price, and ingredients for a recipe
3. The user returns to the main menu after adding

# Alternative Flows
- [Invalid Price] The price must be positive, otherwise an error is printed
- [Duplicate Name] The recipe must have a unique name, otherwise an error is printed
- [No Ingredients] A recipe must have ingredients, otherwise an error is printed
- [Invalid Ingredient Amounts] Ingredients added to a Recipe must have positive amounts, otherwise an error is printed


**Note**: An error means no recipe is added to the recipe list