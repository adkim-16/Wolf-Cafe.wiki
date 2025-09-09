# Preconditions
- User has the Staff role

# Main Flow
1. User will be shown a list of all Items
2. User will select edit on an Item
3. After selecting edit, a form will be pre-filled with existing values
4. The user can edit the price and description
5. After editing, the user returns to the Item list

# Alternative Flows
- [Cannot Edit] If the Item is deleted by a concurrent user. Error is printed
- [Invalid Price] The price must be a positive number, otherwise an error is printed
- [Empty Description] If the updated description is empty, an error message is displayed
