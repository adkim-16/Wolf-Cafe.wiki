# Overview:
In addition to the existing functionality of CoffeeMaker, WolfCafe adds three user roles: Admin, Staff, and Customer. These roles will come with unique permissions such as modifying staff, customers, and orders. Developer and User guides will also be included in this project. WolfCafe aims to promote human flourishing and will target the five central domains: happiness and life satisfaction, mental and physical health, meaning and purpose, character and virtue, and close social relationships.

# Glossary
_Define any terms and user roles here_
## User Roles
* <ins>Customer</ins>: users with User Creation, and Order Placement permissions
* <ins>Barista</ins>: users with Order Fulfillment, Recipe Management, and Order History permissions
* <ins>Manager</ins>: users with the Inventory Management, and Order History permissions
* <ins>Administrator</ins>: users of the staff role with permissions extended to User Management, and Tax Management

## User Permissions
* User Creation
    * Create User
* Order Placement
    * Request Order
    * Pickup Order
* Order Fulfillment 
    * Fulfill Order
* Recipe Management
    * Add Recipe
    * Delete Recipe
    * Edit Recipe
* Inventory Management
    * Update Inventory
    * Add Ingredients
    * Add Item
    * Edit Item
    * Delete Item
* User Management
    * Create User
    * Edit User
    * Delete User
* Tax Management
    * Edit Tax Rate
* Order History
    * View order history

# Functional Requirements: 
### [[Use Case 1: Display Menu]]

### [[Use Case 2: Add Recipe]]

### [[Use Case 3: Delete Recipe]]

### [[Use Case 4: Edit Recipe]]

### [[Use Case 5: Update Inventory]]

### [[Use Case 6: Request Order]]

### [[Use Case 7: Add Ingredient]]

### [[Use Case 8: Add Staff User]]

### [[Use Case 9: Edit User]]

### [[Use Case 10: Delete User]]

### [[Use Case 11: Fulfill Order]]

### [[Use Case 12: Edit Tax Rate]]

### [[Use Case 13: Register User]]

### [[Use Case 14: Login]]

### [[Use Case 15: Logout]]

### [[Use Case 16: Add Item]]

### [[Use Case 17: Edit Item]]

### [[Use Case 18: Delete Item]]

### [[Use Case 19: Pickup Order]]

### [[Use Case 20: Manage User Role Permissions]]

### [[Use Case 21: View Order History]]

### TA Notes
Model your functional requirements as use cases (each enhancement should map to one or more use cases). Each use case should adhere to the correct template.

Additionally, all functional requirements should include logging information to track things that happen in the system. For each major CRUD operation, there should be a log of the user, their role, and the action.

We recommend that each use case is given its own wiki page. This will simplify some of the details (sequence and class diagrams) you’ll be adding as part of the project iterations.

It is possible that existing requirements from CoffeeMaker will require modification. Any use cases that are modified should be listed with their modifications. Any modified text should be highlighted (in red, bold, or italic text). Include any new or changed logging information associated with the requirement.


## New Features:
### Add User Roles: 
* Staff and Customer
### Update Use Case 6
* Order more than one recipe
### Edit tax rate


# Non-Functional Requirements:
* Can handle more than 20 drinks
* The system should handle at least 1000 concurrent users without lag
* Uses intuitive UI and provides a good experience for users


# Constraints: 
* Project must be finished by April 2025
* Backend must be written in Java

# Questions: 
N/A