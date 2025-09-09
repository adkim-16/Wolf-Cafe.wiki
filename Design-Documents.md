# Design Decisions
**Design Decisions** describe the decisions that you made when creating the design for the new functionality. This is a high level overview of the changes you’re making. Describe the changes at all layers of the system. If you are not making any large changes, state why not. Describe the portions of the system that you’ll reuse and the portion of the system that will stay the same. This section should explain the pieces in your class diagram that will be touched to implement the changes, the reasons for the changes, and the limitations and constraints of the design so that a project manager can evaluate the design’s goals and functionality and so that another programmer could implement the design without additional clarification by you. You should reference the class diagram figure as appropriate.

## Backend Decisions



## Frontend Decisions
### General
* "Wolf Café" Navigation Bar (Maintains similar structure as "Coffee Maker" menu bar)
    * Changes header from "Coffee Maker" to "Wolf Café"
    * Remove link for "Make Recipe" page
    * Pages linked on nav bar dynamically displayed depending on user role and permissions
    * "Logout" button added on the rightmost of the nav bar
        * User role indicated left of "Logout" button (e.g. "(Admin) Logout")
    * Color changed to NC State Red (#CC0000) to be more representative of the name change to "Wolf Café" 
* Pages
    * Removes "Make Recipe" page
* Color Theme
    * Changes element colors to Red (#CC0000), White (#FFFFFF), Black (#111111), and Light Grey (#BBBBBB) to match "Wolf Café"

### Administrator View
* "Wolf Café" Navigation Bar
    * Links new "Manage Users" page
    * Links new "Edit Tax" page
* Adds "Manage Users" page 
    * Page header: "Manage Users"
    * "Add User" button
    * User Table (each row is information of one user)
        * Table headers: "First Name", "Last Name", "Username", "Email", "Role", and "Actions"
        * Actions include "Edit" and "Delete"

Addition of UC 8: Add User
![UC8_Wireframes](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/development/wolf-cafe-frontend/diagrams/UC8_Wireframes.png?raw=true)
Addition of UC 9: Edit User
![UC9_Wireframes](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/development/wolf-cafe-frontend/diagrams/UC9_Wireframes.png?raw=true)
Addition of UC 10: Delete User
![UC10_Wireframes](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/development/wolf-cafe-frontend/diagrams/UC10_Wireframes.png?raw=true)
* Adds "Edit Tax" page

### Staff View
* "Wolf Café" Navigation Bar
    * Links new "Fulfill Order" page
* Adds "Fulfill Order" page 

## Customer View
* "Wolf Café" Navigation Bar
    * Links new "Request Order" page
* Adds "Request Order" page 


