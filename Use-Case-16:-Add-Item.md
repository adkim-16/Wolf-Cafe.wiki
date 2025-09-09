# Preconditions
- User selects the Add Item option from the menu
- User has the Staff role

# Main Flow
1. The user enters the name, description, and price for the Item
2. The user returns to the main menu after adding

# Alternative Flows
- [Invalid Price] The price must be positive, otherwise an error is printed
- [Duplicate Name] The Item must have a unique name, otherwise an error is printed
- [Empty Description] If the description is empty, an error message is displayed
