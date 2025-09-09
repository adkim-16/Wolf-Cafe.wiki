# Developer's Guide

The developer's guide details how to setup, test, and run WolfCafe.

*** 

# Prerequisites
 - Java (21.0.5+)
 - Maven (3.9.9+)
 - MySQL (9.2.0+)

# Import WolfCafe into Eclipse

### Clone Repository
1. From the top menu, go to File > Import
2. Choose Git > Projects from Git, then click Next
3. Select Clone URL, then click Next
4. Paste the Github repo for the project and then click Next
5. Click Finish

### Import Project
1. Go to Smart Import. File > Import
2. General > Existing Projects into Workspace, then click Next
3. Select WolfCafe and click finish

# Import WolfCafe into Intellij

1. Clone the project repository into your desired directory
```
git clone git@github.ncsu.edu:engr-csc326-spring2025/csc326-TP-203-2.git
```
2. Launch Intellij, click Open, and open WolfCafe.

# Setting up WolfCafe

## Populating /.application.properties
1. Copy the existing /.application.properties.template for both the main and test directories.
2. Input your database password into ```spring.datasource.password```
3. Input your jwt-secret into ```app.jwt-secret```
4. Input your admin-user-password into ```app.admin-user-password```

***

## Run Tests

### Backend
For intellij, Build and Run:
1. java 21 SDK of 'wolf-cafe' module
2. -ea

For eclipse, right click the test folder and click run JUnit Tests

### Frontend
In the console, go into the frontend directory and run
```
npm install
npm run test
```


## Run Builds

### Run Maven Build
For Intellij, create a Maven configuration and run with ```spring-boot:run``` in the directory ```wolf-cafe```

For Eclipse, right click the backend/src folder, click 
1. Run As > Java Application > WolfCafeApplication > OK
# 

### Run React Front-end
In the console, go into the frontend directory and run
```
npm install
npm run dev
```

***

# REST API Information

Postman is the preferred tool to test API endpoints. Besides endpoints in Auth, every other endpoint requires a valid JWT token for authentication.

### Auth
1. To register, make a ```POST``` request to ```/api/auth/register``` along with valid name, username, email, and password.
2. To login, make a ```POST``` request to ```/api/auth/register``` along with a valid username and password.
3. To logout, make a ```DELETE``` request to ```/api/auth/user/{id}``` along with the user id.

### Ingredients
1. To list all ingredients, make a ```GET``` request to ```/api/ingredients```.  
2. To retrieve one ingredient by ID, make a ```GET``` request to ```/api/ingredients/{id}```.  
3. To create a new ingredient, make a ```POST``` request to ```/api/ingredients``` with a JSON body containing `name` and `amount`.

### Inventory
1. To view the current inventory, make a ```GET``` request to ```/api/inventory```.  
2. To add stock, make a ```PUT``` request to ```/api/inventory``` with a JSON body containing the ingredient quantities to add (e.g. `coffee`, `milk`, `sugar`, `chocolate`).

### Item
1. To list all items, make a ```GET``` request to ```/api/items```.  
2. To retrieve one item by ID, make a ```GET``` request to ```/api/items/{id}```.  
3. To create a new item, make a ```POST``` request to ```/api/items``` with a JSON body containing `name` and `price`.  
4. To update an item, make a ```PUT``` request to ```/api/items/{id}``` with a JSON body containing the updated `name` and/or `price`.  
5. To delete an item, make a ```DELETE``` request to ```/api/items/{id}```.

### MakeRecipe
1. To make a recipe, make a ```POST``` request to ```/api/makerecipe/{name}``` with the amount paid in the request body (integer).  
   Returns the change due or an error if funds/inventory are insufficient.

### Order
1. To retrieve an order by ID, make a ```GET``` request to ```/api/orders/{id}```.  
2. To list all orders, make a ```GET``` request to ```/api/orders```.  
3. To list orders for a customer, make a ```GET``` request to ```/api/orders/customers/{id}```.  
4. To list pending orders for a customer, make a ```GET``` request to ```/api/orders/customers/{id}/pending```.  
5. To list ready orders for a customer, make a ```GET``` request to ```/api/orders/customers/{id}/ready```.  
6. To list all pending orders, make a ```GET``` request to ```/api/orders/pending```.  
7. To create a new order, make a ```POST``` request to ```/api/orders``` with a JSON body containing order details.  
8. To fulfill an order, make a ```POST``` request to ```/api/orders/{id}/fulfill```.  
9. To mark an order as picked up, make a ```POST``` request to ```/api/orders/{id}/pickup```.  
10. To cancel an order, make a ```POST``` request to ```/api/orders/{id}/cancel```.  
11. To delete an order, make a ```DELETE``` request to ```/api/orders/{id}```.

### Recipe
1. To list all recipes, make a ```GET``` request to ```/api/recipes```.  
2. To retrieve one recipe by name, make a ```GET``` request to ```/api/recipes/{name}```.  
3. To create a new recipe, make a ```POST``` request to ```/api/recipes``` with a JSON body containing `name`, `price`, and `ingredients`.  
4. To update a recipe, make a ```PUT``` request to ```/api/recipes/{name}``` with a JSON body of the updated recipe.  
5. To delete a recipe, make a ```DELETE``` request to ```/api/recipes/{id}```.

### Tax Rate
1. To view the current tax rate, make a ```GET``` request to ```/api/tax-rate```.  
2. To update the tax rate, make a ```PUT``` request to ```/api/tax-rate``` with a JSON body containing `rate`.

### User
1. To list all users, make a ```GET``` request to ```/api/users```.  
2. To retrieve one user by ID, make a ```GET``` request to ```/api/users/{id}```.  
3. To create a non-customer user, make a ```POST``` request to ```/api/users``` with a JSON body containing the user details (excluding `CUSTOMER` role).  
4. To update a user, make a ```PUT``` request to ```/api/users/{id}``` with a JSON body of the updated user.  
5. To delete a user, make a ```DELETE``` request to ```/api/users/{id}```.
