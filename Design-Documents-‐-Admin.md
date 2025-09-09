# Design Decisions
## Frontend Decisions
For the Admin view, we focused on two primary capabilities; managing users and editing the sales tax rate. We created separate pages for each function, "Manage Users" and "Edit Sales Tax," which are linked directly in the Admin navigation bar.

### Users
- The "Manage Users" page displays a user table with columns for First Name, Last Name, Username, Email, and Role, along with action buttons for "Edit" and "Delete." 
- Admins can use the "Add User" button to open a form with fields for First Name, Last Name, Username, Email, and Role (Admin, Staff, or Customer), with a "Save" button to create new users. 
- From the "Edit" button in the Users table, the Admin may access the "Edit User" form, which allows Admins to update any of these fields for existing users.

### Tax
- The "Edit Sales Tax" page enables Admins to update the sales tax rate applied to orders, ensuring accurate tax calculations for user transactions.

These decisions streamline the Admin interface, focusing on key tasks with clear, easy-to-use pages.
## Backend Decisions
### Users
- The provided functionality for registering customer users and logging in works well for our use cases, so we don't need to change it much. We modeled the other actions like adding, updating, and deleting similarly to the other services like Recipe and Item.

### Tax
- The tax rate needs to persist and is not really tied to any other existing persistence class, so we made it its own Entity, DTO, Controller, and Service. This ensures encapsulation from other packages.

# Frontend Design Elements
### General Changelog
* "Wolf Café" Navigation Bar
    * Links new "Manage Users" page
    * Links new "Edit Tax" page
* Adds "Manage Users" page 
    * Page header: "Manage Users"
    * "Add User" button
    * User Table (each row is information of one user)
        * Table headers: "First Name", "Last Name", "Username", "Email", "Role", and "Actions"
        * Actions include "Edit" and "Delete"
* Adds "Edit Tax" page

## Static & Dynamic Design - Admin Flow Maps
### UC 8: Add Staff User
![UC8_Wireframes](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/development/wolf-cafe-frontend/diagrams/UC8_Wireframes.png?raw=true)
### Changelog
* Adds "Add User" form
    * Input field for "First Name"
    * Input field for "Last Name"
    * Input field for "Username"
    * Input field for "Email"
    * Dropdown menu for "Role", with selections Admin, Staff, and Customer
    * "Save" button to create new user
### UC 9: Edit User
![UC9_Wireframes](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/development/wolf-cafe-frontend/diagrams/UC9_Wireframes.png?raw=true)
### Changelog
* Adds "Edit User" form
    * Input field for "First Name"
    * Input field for "Last Name"
    * Input field for "Username"
    * Input field for "Email"
    * Dropdown menu for "Role", with selections Admin, Staff, and Customer
    * "Save" button to update existing user
### UC 10: Delete User
![UC10_Wireframes](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/development/wolf-cafe-frontend/diagrams/UC10_Wireframes.png?raw=true)
### Changelog
* Adds "Delete" button to delete a user from the system

<Iteration 2A - Add wireframes for Admin Edit Tax rate>
### UC 12: Edit Tax Rate
![](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/eliang/2A_FE_designs/wolf-cafe-frontend/diagrams/UC12_Wireframes.png)
### Changelog
* Adds "Edit Tax" page
    * Page header: "Tax Rate"
    * Input field for "Sales Tax Rate"
    * "Edit" button to modify system sales tax
    * "Save" button to save new sales tax value to system

# Backend Design Elements

## Static Design - Class Diagram
![Class Diagram](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/backend-static-design/wolf-cafe-backend/diagrams/static_design.png)

## Dynamic Design - Sequence Diagrams
### UC 8: Add Staff User
![Add User](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-backend/diagrams/uc8_sequence.png)
### UC 9: Edit User
![Edit User](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-backend/diagrams/uc9_sequence.png)
### UC 10: Delete User
![Delete User](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-backend/diagrams/uc10_sequence.png)
### UC 12: Edit Tax Rate
![Edit Tax Rate](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/main/wolf-cafe-backend/diagrams/uc12_sequence.png)