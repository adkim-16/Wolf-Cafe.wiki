
# Design Decisions
## Frontend Decisions
The frontend will follow the design choices from CoffeeMaker for making an Order (Customer View) and logging in and logging out also represented in other design documents. The customer will be able to browse available menu items or recipes, add selected items to their order, and pay a quantity amount. 
## Backend Decisions
### Recipe
- Most of the functionality regarding Recipes does not need to be changed, since it's mainly new services that need to use Recipe, which does not require any changes to Recipe itself. The only thing that has really changed is authentication but that is configurable outside of the business logic.

### Items
- The functionality provided by the teaching staff encompasses all of the requirements laid out in the problem statement already, with the exception of a couple more error checks. For the most part though, it is also untouched.

### Order
- The order functionality also necessitates the creation of new classes in all parts of the backend stack. For representing the status of orders, we decided to add it as a field in the Order object itself to support the Order History enhancement later. By labeling an Order as fulfilled instead of deleting it, we can reference it later in the Order History. This also lets us get any pending orders for any customer, even if they have multiple pending orders. For the API design, we decided on a POST /{id}/verb style to show that the endpoint was a direct action on a singular instance of an Order.
# UC 14: Login 
This is also reflected for other feature based roles: admin and staff
## Frontend Design Element - Flow Map
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/fclin/FE-login-design/wolf-cafe-frontend/diagrams/UC14_Wireframe.png)
## Sequence Diagram 
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/fclin/FE-login-design/wolf-cafe-backend/diagrams/uc14_sequence.png)
# UC 15: Log Out
This is also reflected for other feature based roles: admin and staff
## Frontend Design Element - Flow Map
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/fclin/FE-login-design/wolf-cafe-frontend/diagrams/UC15_Wireframe.png)


# UC 6: Request Order
## Frontend Design Element - Flow Map
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/eliang/2A_FE_designs/wolf-cafe-frontend/diagrams/UC6_Wireframes.png)

## Sequence Diagram 
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-backend/diagrams/uc6_sequence.png)
# UC 19: Pick Up Order
## Frontend Design Element - Flow Map
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/eliang/2A_FE_designs/wolf-cafe-frontend/diagrams/UC19_Wireframes.png)

## Sequence Diagram 
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-backend/diagrams/uc19_sequence.png)
# Static Design
![Class Diagram](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/backend-static-design/wolf-cafe-backend/diagrams/static_design.png)
