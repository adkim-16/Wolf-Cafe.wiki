Specific to UC 16: Add item, 17: edit item, 18: delete item
# Design Decisions
## Frontend Decisions
For the Staff view, we prioritized three core functions: adding, editing, and deleting menu items. To enhance usability, we designed dedicated pages for each function, all managed under the Menu Item Page, ensuring a consistent experience across actions. We also applied the same structured approach when adding or editing recipes.

The Menu Item Page presents a table listing all existing menu items, with columns for Item Name, Description, and Price, along with Edit and Delete action buttons. At the center, an Add Item button directs users to a separate page where they can enter a new item's name, description, and price. Once added, the new item appears in the table.

The Edit button navigates to an editing page where users can modify an item's name, description, and price, with changes reflecting in the table upon saving. The Delete button removes the item from the menu.

This design ensures a streamlined and intuitive interface, allowing staff to efficiently manage menu items with minimal friction. Overall, use cases for Staff functionalities such as anything to do with Recipe, Ingredient, and Inventory remains unchanged from the coffeemaker. 

## Backend Decisions
### Recipe
- Most of the functionality regarding Recipes does not need to be changed, since it's mainly new services that need to use Recipe, which does not require any changes to Recipe itself. The only thing that has really changed is authentication but that is configurable outside of the business logic.

### Ingredients
- Since Recipe also does not need to change, neither does Ingredient. The endpoints for Ingredient need to be restricted to Staff only, but this is configurable outside of the business logic.

### Inventory
- There were no changes necessary for Inventory to accommodate the new enhancements The endpoints for Inventory need to be restricted to Staff only, but this is configurable outside of the business logic.

### Items
- The functionality provided by the teaching staff encompasses all of the requirements laid out in the problem statement already, with the exception of a couple more error checks. For the most part though, it is also untouched.

### Order
- The order functionality also necessitates the creation of new classes in all parts of the backend stack. For representing the status of orders, we decided to add it as a field in the Order object itself to support the Order History enhancement later. By labeling an Order as fulfilled instead of deleting it, we can reference it later in the Order History. For the API design, we decided on a POST /{id}/verb style to show that the endpoint was a direct action on a singular instance of an Order.

# UC 16: Add Item
## Frontend Design Element - Flow Map
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-frontend/diagrams/UC16_Wireframes.png)
### Changelog
* Adds "Add Item" form
* Input field for "Item Name"
* Input field for "Item Description"
* Input field for "Item Price"
* "Save" button to create new Item


## Sequence Diagram 
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-backend/diagrams/uc16_sequence.png)
# UC 17: Edit Item
## Frontend Design Element - Flow Map
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-frontend/diagrams/UC17_Wireframe.png)
### Changelog
* Adds "Edit Item" form
* Input field for "Item Name"
* Input field for "Item Description"
* Input field for "Item Price"
* "Save" button to create new Item

## Sequence Diagram 
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-backend/diagrams/uc17_sequence.png)
# UC 18: Delete Item
## Frontend Design Element - Flow Map
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-frontend/diagrams/UC18_Wireframe.png)
### Changelog
* Adds "Delete" Item button

## Sequence Diagram 
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-backend/diagrams/uc18_sequence.png)

# UC 11: FulFill Order
## Frontend Design Element - Flow Map
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/eliang/2A_FE_designs/wolf-cafe-frontend/diagrams/UC11_Wireframes.png)

## Sequence Diagram
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-backend/diagrams/uc11_sequence.png)

# UC 21: Order History
## Frontend Design Element - Flow Map
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-frontend/diagrams/UC21_Wireframes.png)
# Static Design
![Class Diagram](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/backend-static-design/wolf-cafe-backend/diagrams/static_design.png)
