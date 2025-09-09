# Preconditions
- User has the Admin role

# Main Flow
1. The user goes to the Manage Users page.
2. The user presses the "Add User" button.
3. The user enters a name, username, email, and password.
4. The user selects "Staff" for the user "role".
5. The user presses the "Save" button.
5. The Staff user is created with the given information.

# Alternative Flows
- [Invalid Permissions] A non-admin user should get Permission Denied when trying to access the page
- [Invalid Email] If an invalid email is entered, an error message is displayed
- [Duplicate Username/Email] If the entered username or email is a duplicate, an error message is displayed
- [Missing Field(s)] If a field (First Name, Last Name, User name, Email, or Role) is empty, an error message, "Missing input field(s)" is displayed, and the user is not created 
