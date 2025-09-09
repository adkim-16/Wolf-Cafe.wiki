# Preconditions

- User is on the Order page
- User is registered with the customer permissions
- User has requested an order (via [UC6: Request Order](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/wiki/Use-Case-6:-Request-Order))
- Staff User has fulfilled requested order (via [UC 11: Fulfill Order](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/wiki/Use-Case-11:-Fulfill-Order))

# Main Flow

1. User is shown the message "Your order is being prepared" when a staff member begins to fulfill their order 
2. User is shown the message "Your order is ready for pickup!" on their Customer Display screen when the order has been fulfilled
2. User picks up their requested order from the designated area
3. User is shown the message "Order has been picked up." on their customer Display screen

# Postconditions

- The system updates the order status to "Completed." 

# Alternative Flows
* [Insufficient inventory] If there are not enough ingredients to complete an item in the user's order, the order will be cancelled and an error message will be displayed to the user indicating order cancellation due to out-of-stock items
