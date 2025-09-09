Management expects at least 3 system tests per updated or new use case.

# UC 6: Request Order

---

-   Testing Overview: This is to test the functionality of UC 6: Request order, where the customer can select a recipe or order to be made. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary:
    - Staff and customer users should be included.
    -   A recipe for a beverage, Coffee, should exist.
    -   A recipe for an item, Bage,l should exist.
    -   Ingredients for these items should exist and have sufficient amounts in the Inventory.
-   Test Plan: The test plan should include:

    -   ### Test ID: Request Beverage Order
    -   Test Description:
        -   A user logs in as a customer
        -   Customer navigates to Order page
        -   The customer selects Coffee to order
    -   Expected Results:
        -   The customer seethat s they have submitted their order
        - A staff member can see the order on the Pending Order page
    -   Actual Results:

        -   The customer sees an order placed success page with their order details, and on the staff side, they see an order that needs to be fulfilled

    -   ### Test ID: Request Item Order
    -   Test Description:
        -   A user logs in as a customer
        -   Customer navigates to Order page
        -   The customer selects Bagel to order
    -   Expected Results:
        -   The customer seesthat  they have submitted their order
        - A staff member can see the order on the Pending Order page
    -   Actual Results:

        -   The customer sees an order placed success page with their order details, and on the staff side, they see an order that needs to be fulfilled

    -   ### Test ID: Request Order with Insufficient Money
    -   Test Description:
        -   A user logs in as a customer
        -   Customer navigates to Order page
        -   The customer selects Bagel to order
    -   Expected Results:
        -   The system displays an error message.
        -   The customer does not have any submitted orders
         The stafff member does not see the order on the Pending Order page
    -   Actual Results:
        -   A message appears saying insufficient funds, and the order is not placed

# UC 8: Add User

---

-   Testing Overview: This is to test the functionality of UC 8: Add User, where administrators can add new users to the system. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: The admin user and password need to exist
-   Test Plan:

    -   ### Test ID: Add Staff User
    -   Test Description:

        1.  Log in as admin
        2.  Go to Mthe anage Users page
        3.  Add user with username "staff", password "password, and user role "Staff"

    -   Expected Results:
        -   User named staff with role Staff shows in Manage Users
        -   A user can log in with this username and password combination
    -   Actual Results:

        -   User named staff appears in the table underManage Userss, with their name, password, and role

    -   ### Test ID: Add Customer User
    -   Test Description:

        1.  Log in as admin
        2.  Go to the Manage Users page
        3.  Add user with username "customer", password "password, and user role "Customer"

    -   Expected Results:

        -   User named customer with role Customer shows in Manage Users
        -   A user can log in with this username and password combination

    -   Actual Results:

         The userr named customer appears in the table under Manage Users, with their name, password, and role

    -   ### Test ID: Add User without Permission
    -   Test Description:

        1.  Log in as staff
        2.  Go to the Manage Users page

    -   Expected Results:

        -   System displays Permission Denied

    -   Actual Results:
        -   Page does not exist for staff permissions

# UC 9: Edit User

---

-   Testing Overview: This is to test the functionality of UC 9: Edit User, where administrators can create and edit users of the system. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: An admin user, a staff user, and a customer user need to exist
-   Test Plan:

    -   ### Test ID: Edit Customer to Staff
    -   Test Description:

        1.  Log in as admin
        2.  Go to the Manage Users page
        3.  Select the customer user to edit.
        4.  Change the user's role to customer.

    -   Expected Results:

        -   The customer user is changed to a staff role in the system page
        -   If a user logs in with the changed user, they have Staff permissions

    -   Actual Results:

        -   The user role is reflected in the manage users page from customer to staff, and now has staff permissions

    -   ### Test ID: Edit Barista to Customer
    -   Test Description:

        1.  Log in as admin
        2.  Go tothe  Manage Users page
        3.  Select the staff user to edit.
        4.  Change the user's role to staff.

    -   Expected Results:

        -   The staff user is changed to a customer role on the system page
        -   If a user logs in with the changed user, they have Customer permissions

    -   Actual Results:

        -   

    -   ### Test ID: Edit User without Permission
    -   Test Description:

        1.  Log in as staff
        2.  Go to the Manage Users page

    -   Expected Results:

        -   System displays Permission Denied

    -   Actual Results:

        -   Page does not exist for staff permissions

# UC 10: Delete User

---

-   Testing Overview: This is to test the functionality of UC 10: Delete User, where administrators can create and delete users of the system. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: An admin user, a staff user, and a customer user need to exist
-   Test Plan:

    -   ### Test ID: Delete Customer User
    -   Test Description:

        1.  Log in as admin
        2.  Go to the Manage Users page
        3.  Select the customer user to delete.

    -   Expected Results:

        -   The customer user no longer appears in the Manage Users page
        -   The login for this user no longer works

    -   Actual Results:

        -   The customer no longer appears in the manage users page, andthe  login does not work for the deleted customer user and password

    -   ### Test ID: Delete Staff User
    -   Test Description:

        1.  Log in as admin
        2.  Go to the Manage Users page
        3.  Select the staff user to delete.

    -   Expected Results:

        -   The staff user no longer appears in the Manage Users page
        -   The login for this user no longer works

    -   Actual Results:

        -   The staff no longer appears in the manage users page, andthe  login does not work for the deleted staff user and password

    -   ### Test ID: Delete User without Permission
    -   Test Description:

        1.  Log in as staff
        2.  Go to the Manage Users page

    -   Expected Results:

        -   System displays Permission Denied

    -   Actual Results:

        -   Page does not exist for staff permissions

# UC 11: Fulfill Order

---

-   Testing Overview: This is to test the functionality of UC 11: Fulfill Order, where staff members can fulfill customer orders by making the order and taking it off the pending list. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary:
    -   A staff and customer user should exist.
    -   A recipe for a beverage, Coffee should exist.
    -   A recipe for an it, a Bagel should exist.
    -   Ingredients for these items should exist and have sufficient amounts in the Inventory.
-   Test Plan:

    -   ### Test ID: Fulfill Beverage Order
    -   Test Description:
        1. A user logs in as a customer
        2. The customer user goes to the Order page
        3. The customer places an order for Coffee with enough money.
        4. Another user logs in as a staff user.
        5. The staff user goes to the Pending Orders page
        6. The staff user selects the customer's order to fulfill.
    -   Expected Results:
        -   The ingredient amounts for the recipe are subtracted from the Inventory amounts.
        -   The order is removed from the pending list.
        -   The customer user is notified that their order is ready.
    -   Actual Results:

        -   The order is removed from the pending list, and the inventory is updated to reflect the change

    -   ### Test ID: Fulfill Item Order
    -   Test Description:
        1. A user logs in as a customer
        2. The customer user goes to the Order page
        3. The customer places an order for a Bagel with enough money.
        4. Another user logs in as a staff user.
        5. The staff user goes to the Pending Orders page
        6. The staff user selects the customer's order to fulfill.
    -   Expected Results:
        -   The ingredient amounts for the recipe are subtracted from the Inventory amounts.
        -   The order is removed from the pending list.
        -   The customer user is notified that their order is ready.
    -   Actual Results:

        -   Pages do not exist

    -   ### Test ID: Fulfill Order with Insufficient Ingredients
    -   Test Description:
        1. A user logs in as a customer
        2. The customer user goes to the Order page
        3. The customer places an order for a Bagel with enough money.
        4. Another user logs in as a staff user.
        5. The staff user goes to the Pending Orders page
        6. The staff user selects the customer's order to fulfill.
    -   Expected Results:
        -   An error message is displayed indicating there are insufficient ingredients in the Inventory
        -   The ingredient amounts for the recipe are not subtracted from the Inventory amounts.
        -   The order is not removed from the pending list.
        -   The customer user is not notified that their order is ready.
    -   Actual Results:
        -   Pages do not exist

# UC 12: Edit Tax Rate

---

-   Testing Overview: This is to test the functionality of UC 12: Edit Tax Rate, where administrators can set the tax rate of the system. This use case also requires the implementation of a system-wide tax rate, which must also be tested. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary:

    -   An admin user and a customer user must exist.
    -   A recipe for a beverage, Coffee, should exist with a price of 100.
    -   Ingredients for these items should exist and have sufficient amounts in the Inventory.
    -   The tax rate must be set to 3%

-   Test Plan:

    -   ### Test ID: Order Beverage with Tax Rate
    -   Test Description:
        1. A user logs in as a customer
        2. The customer goes to the Order page
        3. The customer selects Coffee to order.
    -   Expected Results:
        -   The customer is charged 103, which correctly includes the 3% tax rate
    -   Actual Results:

        - The order page and system tax rate do not exist.

    -   ### Test ID: Edit Tax Rate as Admin
    -   Test Description:
        1. A user logs in as admin
        2. The user goes to the Edit Tax Rate page
        3. The user changes the tax rate to 6%.
        4. Another user logs in as a customer.
        5. The customer navigates to the Order page.
        6. The customer orders a Coffee.
    -   Expected Results:
        -   The customer is charged 106, which correctly includes the updated 6% tax rate
    -   Actual Results:

        - The Order page and the Edit Tax Rate page do not exist.

    -   ### Test ID: Edit Tax Rate without Permissions
    -   Test Description:
        1. A user logs in as staff
        2. The user goes to the Edit Tax Rate page
    -   Expected Results:
        -   The system displays Permission Denied
    -   Actual Results:
        -   Edit Tax Rate Page does not exist.

# UC 13: Create User

---

-   Testing Overview: This is to test the functionality of UC 13: Create User, where the user creates an account for the system. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: 
-   Test Plan:

    -   ### Test ID: Create Staff User
    -   Test Description:

        1.  Press "Create User"
        2.  Select "Staff" for "User Role"
        3.  Enter "Staff Authentication Code"
        4.  Enter new username "staff" and password "password"
        5.  Press "Create User"

    -   Expected Results:
        -   User named staff with role Staff shows in Manage Users
        -   A user can log in with this username and password combination
    -   Actual Results:

        -   Page does not exist

    -   ### Test ID: Create Customer User
    -   Test Description:

        1.  Press "Create User"
        2.  Select "Customer" for "User Role"
        3.  Enter new username "customer" and password "password"
        4.  Press "Create User"

    -   Expected Results:

        -   User named customer with role Customer shows in Manage Users
        -   A user canlog in with this username and password combination

    -   Actual Results:

        -   Page does not exist

    -   ### Test ID: Create User duplicate 
    -   Test Data summary: username customer exists
    -   Test Description:

        1.  Press "Create User"
        2.  Select "Customer" for "User Role"
        3.  Enter new username "customer" and password "password"
        4.  Press "Create User"

    -   Expected Results:

        -   System displays error message "User name is taken"

    -   Actual Results:
        -   Page does not exist
# UC 14: Login

---

-   Testing Overview: This is to test the functionality of UC 14: Login, where e user with a valid account can log into the system. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: 
    - User Staff exists
    - User customer exists
    - User Admin exists (cannot be deleted)
-   Test Plan:

    -   ### Test ID: Login Staff
    -   Test Description: Log in as a staff member (barista/manager)

        1.  Press "Login"
        2.  Enter the username and password associated with a staff member
        3.  Press "Login"

    -   Expected Results:
        -   User as a staff member has access to selected page options like fulfill order/inventory/recipe
        -   A user can log in with this username and password combination
    -   Actual Results:

        -   The webpage shows pages fulfill order, inventory, and recipe 

    -   ### Test ID: Login as customer
    -   Test Description: user customer exists and has access to the webpage

        1.  Press "Login"
        2.  Enter the username and password associated with a customer
        3.  Press "Login"

    -   Expected Results:

        -   User as a customer has access to selected page options, like request order
        -   A user can log in with this username and password combination

    -   Actual Results:

        -   Page shows access to request order and no other

    -   ### Test ID: Login as admin
    -   Test Description: The user has access to the webpage

        
        1.  Press "Login"
        2.  Enter the username and password associated with an admin
        3.  Press "Login"

    -   Expected Results:

        -   User asana admin has access to selected pagoptionson like manage users, edit tax rate
        -   A user can login with this username and password combination

    -   Actual Results:
        -   Page shows access to edit tax rate, edit user

# UC 15: Logout

---

-   Testing Overview: This is to test the functionality of UC 15: Logout, where a user with an account can log in to the system and be able to log out either as a different user or out of the system. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: 
    - User Staff exists
    - User customer exists
-   Test Plan:

    -   ### Test ID: Logout Staff
    -   Test Description: Already logged in as a staff and test the log out function

        1.  Press "Logout."

    -   Expected Results:
        -   User is logged, out and access to staff pages is disabled
    -   Actual Results:

        -   User is logged,d out and access to staff pages is disabled

    -   ### Test ID: Logout as customer
    -   Test Description: Already logged in as a customer and test the log out function

        1.  Press "Logout."

    -   Expected Results:

        -   User is logged out, and access to customer pages is disabled

    -   Actual Results:

        -   User is logged out, and access to staff pages is disabled

    -   ### Test ID: Log out as no user
    -   Test Description: Do not be logged in as a user and attempt to log out

        
        1.  Press "Logout."

    -   Expected Results:

        -  No action is taken, as no user is logged in
        -  Still has no access to any pages

    -   Actual Results:
        -   No action is taken, no access to any pages

# UC 16: Add Item

---

-   Testing Overview: This is to test the functionality of UC 16: Add Item, where the user can add a new item to the menu items. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: 
    - The user must be logged in as a staff member
-   Test Plan:

    -   ### Test ID: Add Item with valid fields
    -   Test Description: 

        1.  Press the "Items" header page
        2.  Press the "Add Item" button on the page
        3.  Enter
            Item Name: "Bagel"
            Item Description: "Bagel that is lightly toasted and served with cream cheese"
            Item Price: $ 7.00"
        4.  Press the "Add Item" button

    -   Expected Results:
        -   The newly added item should appear on the menu items page 
        -   The item can now be deleted or edited
        -   This new change can be seen in the request order page, under the customer permissions
    -   Actual Results:
        -   The newly added item should appear on the menu items page with the two new buttons (delete, edit)

    -   ### Test ID: Add duplicate item
    -   Test Description: 
        - Item with name "Bagel" already exists

        1.  Press the "Items" header page
        2.  Press the "Add Item" button on the page
        3.  Enter
            Item Name: "Bagel"
            Item Description: "Bagel that is lightly toasted and served with cream cheese"
            Item Price: $"7.00"
        4.  Press the "Add Item" button

    -   Expected Results:
        - An error message indicates "Bagel" item already exists 
        - A duplicate "Bagel" item is not added
    -   Actual Results:
        -   An error message indicates "Bagel" item already exists

    -   ### Test ID: Add Item with invalid fields
    -   Test Description: Adding an item with a negative price field
        
        1.  Press the "Items" header page
        2.  Press the "Add Item" button on the page
        3.  Enter
            Item Name: "Bagel"
            Item Description: "Bagel that is lightly toasted and served with cream cheese"
            Item Price: $"-7.00"
        4.  Press the "Add Item" button

    -   Expected Results:
        -  An error message indicates "Item Price" cannot be a negative number
        -  "Bagel" item is not added

    -   Actual Results:
        - Error message appears, andthe  item is not added


# UC 17: Edit Item

---

-   Testing Overview: This is to test the functionality of UC 17: Edit Item, to test whether an item can be edited and updated in the system. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: 
    - User (Staff) must be logged in 
    - There exist Menu Items
      - "Dasani", "Water Bottle", "$5.00"
      - "Pickle Shirt", "Unisex t-shirt with a pickle image", "$20.00"
-   Test Plan:

    -   ### Test ID: Edit Item 1 with a different name field
    -   Test Description: 

        1.  Press the "Items" header page
        2.  Press the "Edit" button on the menu table that goes with the "Dasani" item
        3.  Replace the Item Name "Dasani" with "Deer Park"
        4.  Press the "Save" button

    -   Expected Results:
        -   Item is updated to the new item name "Deer Park" in the item menu
        -   This new change can be seen in the request order page, under the customer permissions
    -   Actual Results:
        -   Item is updated to "Deer Park" in the menu page

    -   ### Test ID: Edit Item 1 with a different description field
    -   Test Description: 

        1.  Press the "Items" header page
        2.  Press the "Edit" button on the menu table that goes with the "Dasani" item
        3.  Replace the Item Description "Water Bottle" with "100% Natural Spring Water"
        4.  Press the "Save" button

    -   Expected Results:
        -   Item "Dasani" Description is updated with the new description under the menu item table
        -   This new change can be seen in the request order page, under the customer permissions

    -   Actual Results:
        -   Item description is changed

    -   ### Test ID: Edit Item Price field with invalid price 
    -   Test Description: 
        
        Test Description: 

        1.  Press the "Items" header page
        2.  Press the "Edit" button on the menu table that goes with the "Dasani" item
        3.  Replace the Item Description "7.00" with "-8.00"
        4.  Press the "Save" button

    -   Expected Results:
        -  Error message appears, indicating price cannot be a negative number
        -  The itemis not updated 

    -   Actual Results:
        - The item is not updated, and an error message appears
# UC 18: Delete Item

---

-   Testing Overview: This is to test the functionality of UC 18: Delete Item, where existing menu items can be deleted from the system and reflected in different pages. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: 
    - User (Staff) must be logged in 
    - There exist Menu Items
      - "Dasani", "Water Bottle", "$5.00"
      - "Pickle Shirt", "Unisex t-shirt with a pickle image", "$20.00"
-   Test Plan:

    -   ### Test ID: Delete Valid Item
    -   Test Description: Delete one item from the items page

        1.  Press the "Items" header page
        2.  Press the "Delete" button on the menu table that goes with the "Dasani" item

    -   Expected Results:
        -  The itemis deleted from the menu page list
        - The item is deleted from the customer request order page
    -   Actual Results:
        -   Item is deleted

    -   ### Test ID: Deleted item 2 
    -   Test Description: Delete all items in the menu item page

        1.  Press the "Items" header page
        2.  Press the "Delete" button on the menu table that goes with the "Pickle Shirt" item

    -   Expected Results:
        - The item is deleted from the menu page list
        - The item is deleted from the customer request order page
        -   There are no other items listed in the menu item page

    -   Actual Results:
        -   Item is deleted, no items exist

    -   ### Test ID: Delete with two staff logged in
    -   Test Description: 
        -   Have two staff members logged in at the same time 
        
        1.  Press the "Items" header page
        2.  Press the "Delete" button on the menu table that goes with the "Pickle Shirt" item for staff 1
        3.  Staff 2 will then do the same action of pressing the delete button

    -   Expected Results:
        -  Staff 1 will see the item deleted, and staff 2 will see a delayed action of the item deletion
        -  Staff 2 will receive an error message saying the item has already been deleted
        -  Overall, the Pickle shirt Item is deleted

    -   Actual Results:
        -   Item is deleted

# UC 19: PickUp Order

---

-   Testing Overview: This is to test the functionality of UC 19: PickUp Order, page, indicating if an order that a customer placed is ready to be picked up after the staff fulfill it. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: 
    - User (Customer) must be logged in
    - The user (customer) must have already placed/requested an order
    - Staff must have already fulfilled/canceled the order
-   Test Plan:

    -   ### Test ID: Ready for pick up
    -   Test Description: 

        1. The staff member has pressed the "fulfill" button

    -   Expected Results:
        -   Customer screen will update to ready for pick up for their order
    -   Actual Results:
        -   Customer page updates to ready for pickup

    -   ### Test ID: Order cancelled
    -   Test Description: 

        1. The staff member has pressed the "cancel" button

    -   Expected Results:
        -   Customer screen will update to order canceled for their order

    -   Actual Results:
        -   Customer page updates to canceled

    -   ### Test ID: Order already picked up
    -   Test Description: 
        
        1. The staff member has pressed the "fulfill" button
        2.  Customer has already picked up the order

    -   Expected Results:
        - The customer order page will show already been picked up 
    -   Actual Results:
        -   Page does not exist
# UC 20: Manage Roles

---

-   Testing Overview: This is to test the functionality of UC 20: Manage roles, where the admin can change or manage the roles for the customer, staff (barista and manager). To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: 
    - User (admin) must be logged in 
    - User Bob (manager) must already exist 
    - User Tom (barista) must already exist 
-   Test Plan:

    -   ### Test ID: Change Manager role
    -   Test Description: 

        1. Navigate to theManage Userss section
        2.A tablee with all theusersr and roleisre listed
        3. Press on the edit button for the manager role (Bob)
        4. Change user role from manager to barista role

    -   Expected Results:
        -   Admin screen will update to barista
        - Bob's functions will be reduced to a barista only, and lose access to manager roles
    -   Actual Results:
        -   Admin managesthe  users table updated from manager to barista and functions changed 

    -   ### Test ID: Chnage barista role
    -   Test Description: 

        1. Navigate to the Manage Users section
        2. A table with all the users and roles is listed
        3. Press on the edit button for the barista role (Tom)
        4. Change user role from barista to manager

    -   Expected Results:
        -   Admin screen will update to the manager
        - Tom's functions will change to a manager only, and lose access to barista roles
    -   Actual Results:
        -   Admin manages the users table, updated from barista to manager and functions changed 


    -   ### Test ID: Change role as a manager
    -   Test Description: 
        
        1.  

    -   Expected Results:
        -  Page does not exist for a manager role, only for an admin role
    -   Actual Results:
        -   Page does not exist

# UC 21: Order History

---

-   Testing Overview: This tests the functionality of UC 21: Order History, a page where staff users can look at order history, or previous orders ordered. To test this, first start the backend and frontend of WolfCafe.
-   Test Data Summary: 
    - User (Customer) must have already placed and picked up orders
    - User (staff) must have already fulfilled or canceled the orders
    - User (Staff) must be logged in 
-   Test Plan:

    -   ### Test ID: Look at the order history
    -   Test Description: 

        1. The barista member navigates to the order history section
        2. The barista selects Order #1 that was placed

    -   Expected Results:
        -   The Order history #1 exists, and all information under it exists, such as item amounts and prices
    -   Actual Results:
        -   Order history with all information exists for #1

    -   ### Test ID: Order history as a customer
    -   Test Description: 

        1.  Customer is logged in
        2.  Customer navigates to the order history page

    -   Expected Results:
        -   Customer does not have access to this page, and does not exist

    -   Actual Results:
        -   Page does not exist for the customer 

    -   ### Test ID: Order history as a manager 
    -   Test Description: 
        
        1 The manager is logged in
        2 The managerrnavigatese to the order history page

    -   Expected Results:
         The mmanagerdoes not have access to this page and does not exist
    -   Actual Results:
        -   Page does not exist
