# Preconditions
- User selected the fulfill order option
- User has the Staff role

# Main Flow
1. User is shown a list of all pending orders
2. User can select an order to fulfill
3. The order is removed from the pending orders list
4. The customer is notified that their order is ready for pickup

# Alternative
- [Insufficient Ingredients] If there are not sufficient ingredients to make the item/recipe in the order, an error message will be displayed.
- [Insufficient Permissions] If the user tries to access the page and does not have the Staff role, Permission Denied is displayed.
