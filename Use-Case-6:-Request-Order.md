# Preconditions

- User is on the Order page
- User is a customer

# Main Flow

1. User is shown a grid of Menu Items with their names, descriptions and prices.
2. User may modify the count for menu items they wish to order, and press the add button to add to their order.
3. The system will display the subtotal and tax for their order.
4. The user can add 15%, 20%, 25%, or custom tip.
5. The user will click 'Pay Total' to submit their order.
6. The user is navigated to the "Order Successful!" page.
7. The user is shown the message "Your order has been placed."

# Alternative
- [Empty Order] If the order has no Recipes or Items, an error message is displayed.
- [Insufficient Ingredients] If there is not enough inventory to fulfill this order, an error message is displayed.