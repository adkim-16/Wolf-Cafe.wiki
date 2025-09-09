# User's Guide

The users's guide details how to use WolfCafe.

***

## Login/Register into WolfCafe

**For Admin, Barista, Manager:**
- To login, enter your username and password and click login.

**For customers:**
- To register, click the register button on the right side of the header. Enter your name, username, email, and password. 

*** 

# Administrator

### Manage Users
When you're first logged in, you'll be directed to a manage users page. The page will show all users registered in the system. In addition, you can add new manager and barista users to the system. By clicking the Add User button, you'll be redirected to an Add User page. Input the name, username, email, role, and password for the user and click save to create a new user.

![Add Users](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/users-guide/wolf-cafe-frontend/diagrams/add-user.png)

![Create Users](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/users-guide/wolf-cafe-frontend/diagrams/create-user.png)

### Edit Tax Rate
Click on the Edit Tax Rate button in the header to navigate to the tax rate page. The number in the Sales Tax Rate is the current tax rate in the system. Edit that number to your desired value and click edit to update the sales tax rate

![Edit Tax Rate](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/users-guide/wolf-cafe-frontend/diagrams/edit-tax-rate.png)

# Manager

### Inventory
Managers are the only role that can update the inventory. You must add an ingredient into the inventory before you can make any recipe. To add an ingredient, click on the Add Ingredient button. This will take you to the Add Ingredient page. Input the name of the ingredient and its starting amount. Then, click Add Ingredient and look for a success response. Once you have your new ingredient, it will show up in the main inventory page.

If you have ingredients within inventory, you'll be able to add amounts to the current amount. Enter the amount of an ingredient you want to add in the same row and click Update Inventory. This will add the amount to current amount.

![Inventory Diagram](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/users-guide/wolf-cafe-frontend/diagrams/inventory.png)

### Items

The items page lists all the items the system contains. Click Add Item to create a new item. Clicking Add Item will bring you to the Add Item page. Enter the item's name, description, and price and then click submit. After you click submit, the page will redirect you back to the items page, listing all items. 

To update an item, click update on the same row as the item, which will bring you to the Update Item page. Update the values and press submit. You'll then be redirected back to the items page.

To delete an item, click Delete on the same row as the item. This will delete the item.

### Recipes
To see all recipes in the system, click the Recipes button in the header. 

# Barista

### Inventory
Click the Inventory Button in the header to view all ingredients in inventory

### Item
Click the Items button in the header to view all items in the system

### Make Recipe

### Recipes
Click Recipes to view all recipes in the system.

To add a recipe, click Add Recipe. In the Add Recipe page, click on existing ingredients to add them to the recipe, and enter the name and price for the recipe. Click Submit to create the recipe.

To edit a recipe, click Edit on the recipe to change. Update the inputs and then click submit.

To delete a recipe, click Delete on the recipe to delete.

### Fulfill Order
Click fulfill orders to view the list of customer orders. To fulfill an order, click Fulfill to remove the order from the list and send it to pickup. Otherwise, click Cancel to reject the order.

# Customer

### Items
Click Items in the header to view all items in the system.

### Recipes
Click Recipes in the header to view all recipes in the system.

### Request Order
Click Request Order to navigate to the order page. Select the items by clicking on the red purchase buttons. Update the quantity purchased by updating the number on the items. You can remove the items from the order by clicking the X icon on the left side of the icon on the order. Select your tip and then click Pay Total to request the order.

![Request and Pay](https://github.ncsu.edu/engr-csc326-spring2025/csc326-TP-203-2/blob/users-guide/wolf-cafe-frontend/diagrams/pay-total.png)