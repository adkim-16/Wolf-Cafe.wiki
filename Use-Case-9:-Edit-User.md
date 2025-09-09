# Preconditions
- User is on the "Manage Users" page
- User has selected the edit user option for a user that exists
- User has the Admin role

# Main Flow
1. User selects "Edit" for a user.
2. The system displays a form pre-filled with the existing data of the user.
3. The user can change any fields.
4. The user clicks "Save".
5. User is redirected back to users page where updated user fields are displayed in the User Table for the selected user.


# Alternative Flows
- [Invalid Email] If the updated email is invalid, an error message is displayed
- [Duplicate Username/Email] If the entered username or email is a duplicate, an error message is displayed
- [Missing Field(s)] If a field (First Name, Last Name, User name, Email, or Role) is empty, an error message, "Missing input field(s)" is displayed, and the user is not created 