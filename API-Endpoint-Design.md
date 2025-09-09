
# Use Case 1: Display Menu
See getRecipes and getItems endpoints

# Use Case 2: Add Recipe
- Function Name: getRecipes()
- Route: GET /recipes/
- Brief Description: Only Staff have permission for this endpoint. This endpoint returns all recipes in the system.

- Function Name: createRecipe(RecipeDto recipeDto)
- Route: POST /recipes/
- Brief Description: Only Staff have permission for this endpoint. This endpoint accesses the recipe list and adds a new recipe with the provided recipe information
- Data: We would call our endpoint PUT /recipes/ and expect the API to return a 200/OK and JSON data that looks like this:
```json
{
  "name": "coffee",
  "price": 5,
  "ingredients": 
  {
   "coffee": {
      "amount": 4,
    }
  }  
}

```
If we call our endpoint instead as PUT /recipe/ with an already existing recipe we would expect to get a 404/Not Found and No recipe added JSON data.

the resulting recipe when we GET /recipe/coffee will be 
```json
{
  "name": "coffee",
  "price": 5,
  "ingredients": 
  {
   "coffee": {
      "amount": 4,
    }
  }  
}
```

# Use Case 3: Delete Recipe
## Only Staff have permission for this endpoint.
- Function Name: deleteRecipe(Long id)
- Route: DELETE /recipes/{id}
- Brief Description: This endpoint accesses the recipe list and edits/updates a targeted recipe and its ingredients
Given that a coffee entry already exists
```json
{
  "name": "coffee",
  "price": 5,
  "ingredients": 
  {
   "coffee": {
      "amount": 4,
    }
  }  
}
```
We would call our endpoint DELETE /recipes/{id} and expect the API to return a 200/OK, the resulting recipe when we GET /recipe/coffee will be an 404/Not Found and No Recipe Found JSON data.

# Use Case 4: Edit Recipe
## Only Staff have permission for this endpoint.
- Function Name: updateRecipe(String name, RecipeDto recipeDto)
- Route: PUT /recipes/{name}
- Brief Description: This endpoint accesses the recipe list and edits/updates a targeted recipe and its ingredients
- Data:
Given that a coffee entry already exists
```json
{
  "name": "coffee",
  "price": 5,
  "ingredients": 
  {
   "coffee": {
      "amount": 4,
    }
  }  
}
```
We will call PUT /recipes/coffee along with the body 
```json
{
  "name": "coffee",
  "price": 5,
  "ingredients": 
  {
   "coffee": {
      "amount": 10,
    }
  }  
}
```
and the resulting entry will now be the API to return a 200/OK and JSON data that looks like this:
```json
{
  "name": "coffee",
  "price": 5,
  "ingredients": 
  {
   "coffee": {
      "amount": 10,
    }
  }  
}
```
If we call our endpoint instead as POST /recipe/{coffee} with a negative noninteger unit we would expect to get a 404/Not Found and No recipe/ingredient added JSON data.


# Use Case 5: update inventory
## update inventory
## Only Staff have permission for this endpoint.
- Function Name: updateInventory(InventoryDto inventoryDto)
- Route: PUT /inventory/
- Brief Description: This endpoint accesses the Inventory to overwrite its ingredients with the new values provided
- Data: 
Given the inventory is:
```json
{
  "id": 1
}
```
If we PUT /inventory/ with the body:
```json
{
  "sugar" : {
    "amount" : 1
  },
  "milk" : {
    "amount" : 1
  },
  "salt": {
    "amount" : 1,
  },
  "mocha": {
    "amount" : 1,
  }
}
```
Then the inventory will look like this:
```json
{
  "id": 1,
  "sugar" : {
    "amount" : 1,
  },
  "milk" : {
    "amount" : 1,
  },
  "salt": {
    "amount" : 1,
  },
  "mocha": {
    "amount" : 1,
  }
}
```
PUT and POST routes also typically return the object that was created/updated, so we would also expect the API to return a 200/OK and the same JSON shown directly above.


# Use Case 6: Request Order
## Request order
## Only Customers have permission for this endpoint.
- Function Name: requestOrder(OrderDTO order)
- Route: POST /orders/
- Brief Description: This endpoint requests an order in the system.
- Data: 
A call POST/orders/ and expect the API to return a 200/OK and JSON data that looks like this, 
```json
{
   "name":"nc su",
   "recipes": {
      "Water": 3
   }
   "items": {}
}
```
If we call our endpoint and there is not enough ingredient by that name, a 409/Conflict and no order placed JSON data.

# Use Case 7: Add Ingredient
## add ingredients
## Only Staff have permission for this endpoint.
- Function Name: createIngredient(IngredientDto ingredientDto)
- Route: PUT /ingredients/(ingredient)
- Brief Description: This endpoint creates a new ingredient with the provided positive value and adds it into the inventory
- Data: 
Given the inventory is:
```json
{
  "id": 1,
  "ingredients": [
    {
      "name": "Chocolate",
      "amount": 10
    }
  ]
}
```
If we POST /ingredients/with the body:
```json
{
  "name": "Milk",
  "amount": 5
}
```
Then the inventory will look like this:
```json
{
  "id": 1,
  "ingredients": [
    {
      "name": "Chocolate",
      "amount": 10
    },
    {
      "name": "Milk",
      "amount": 5
    }
  ]
}
```
PUT and POST routes also typically return the object that was created/updated, so we would also expect the API to return a 200/OK and the same JSON shown directly above.


# Use Case 8: Create Staff User
## Create Staff User
- Function Name: createUser(UserDTO user)
- Route: POST /users/
- Brief Description: This is only accessible by staff. This creates a user in the system. This endpoint can only create staff users; customer users must be created through /register.
- Data: 
POST /users/ with the following information and expect the API to return a 200/OK 
```json
{
  "name": "John State",
  "username": "ncsu",
  "email": "ncsu@ncsu.edu",
  "password": "password",
  "roles": [
    "STAFF"  
  ]
}
```
If we call our endpoint and there is already a user by that name, a 409/Conflict and no user added JSON data. Also the same format if the user information is not entered correctly

# Use Case 9: Edit User
## edit user
- Function Name: editUser(long id, UserDTO user)
- Route: PUT /users/{id}
- Brief Description: This is only accessible by staff. This endpoint edits a user within the system.
- Data:
We would call our endpoint POST /user/{id} and change the password unit from "123password" to "password" and expect the API to return a 200/OK and JSON data that looks like this:
```json
{
  "name": "Jane UNC",
  "username": "unc",
  "email": "jane@unc.edu",
  "password": "password",
  "roles": [
    "CUSTOMER",
    "STAFF"
  ]
}
```
If we call our endpoint instead as POST /user/{id} with a negative noninteger unit we would expect to get a 404/Not Found and No user/id added JSON data.

# Use Case 10: Delete User
## delete user
- Function Name: deleteUser(long id)
- Route: DELETE /users/{id}
- Brief Description: This is only accessible by staff. This endpoint deletes a user from the system
Given this is already in the user log
```json
{
  "name": "John State",
  "username": "ncsu",
  "email": "ncsu@ncsu.edu",
  "password": "password",
  "roles": [
    "STAFF"  
  ]
}
```
DELETE route should typically return the object that was deleted/updated, so we would also expect the API to return a 200/OK and the same JSON shown directly above.

# Use Case 11: Fulfill Order
### Fulfill Order
- Function Name: fulfillOrder(long id)
- Route: POST /orders/{id}/fulfill
- Brief Description: This is only accessible by staff. This endpoint completes a pending order from a customer, removing the used ingredient amounts from the inventory and removing the order from the pending list, marking the order as fulfilled.
When running POST /orders/{id}/fulfill, and expect the 200/OK JSON data response code, and running GET /inventory/ the ingredients should be decreased and other updates to the GET/orders where the {id} that was fulfilled is removed

### Get Pending Orders
- Function Name: getOrders()
- Route: GET /orders/
- Brief Description: This is only accessible by staff. This endpoint returns all orders with the Pending status. 
Running a GET /orders/ a 200/OK response JSON data should appear, and supposing the system already has these orders. 

If we call our endpoint instead as GET /orders/nope we would expect to get a 404/Not Found and no orders found JSON data.


# Use Case 12: Edit Tax Rate
## edit tax rate
- Function Name: updateTaxRate(double taxRate)
- Route: PUT /tax-rate/
- Brief Description: This is only accessible by admin. This edits the tax rate within the system.
- Data: 
Suppose the system already has a tax rate of 3.00, 
```json
{
   3.00
}
```

and calling PUT/tax-rate with 
```json
{
   2.15
}
```
And calling GET /tax-rate/
```json
{
   2.15
}
```
PUT and POST routes also typically return the object that was created/updated, so we would also expect the API to return a 200/OK and the same JSON shown directly above. If we call our endpoint instead as PUT /tax-rate with a negative noninteger unit we would expect to get a 404/Not Found and No tax rate added JSON data.

# User Case 13: Register User
## register user
- Function Name: register(RegisterDTO register)
- Route: POST /register/
- Brief Description: This endpoint creates a customer user.
- Data: 
Callinf POST /register/ with the following information
```json
{
   "name":"nc su",
   "username":"ncsu",
   "email":"ncsu@ncsu.edu"
   "password":"password"
}
```
We expect a 200/OK response JSON code, with the new user added. If POST/register/ user was called with an already existing user with the same username/email we will expect a 409/Conflict and no user added JSON data. 


# Use Case 14: Login
## login
- Function Name: login(String username, String password)
- Route: POST /login/
- Brief Description: This endpoint validates the user and logs them in by returning the JWT token to the user. If invalid, return 401.
- Data: 
Calling POST /login/ we would expect a 200/OK user logged in JSON data 
```json
{
   "usernameOrEmail":"admin",
   "password":"password"
}
```
If there exists no user with the username/email for "admin" expect to get a 404/Not Found and no user found JSON data.

# Use Case 15: Logout

# Use Case 16: Add Item
- Function Name: getItems()
- Route: GET /items/
- Brief Description: Only Staff have permission for this endpoint. This endpoint returns all Items in the system.

- Function Name: addItem(ItemDTO item)
- Route: POST /items/
- Brief Description: This is only accessible by staff. This endpoint adds an item to the system
- Data: 
We would call our endpoint POST /items/ and expect the API to return a 200/OK and JSON data that looks like this:
```json
{
   "name": "t-shirt",
   "description": "this is a store t-shirt",
   "price": 5
}
```
If we call our endpoint instead as POST /items/ with an already existing item we would expect to get a 404/Not Found and No item added JSON data.

# Use Case 17: Edit Item
## edit item
- Function Name: editItem(Long id, ItemDTO item)
- Route: PUT /items/{id}
- Brief Description: This is only accessible by staff. This edits an item in the system with the given id
- Data: 
We would call our endpoint PUT /items/{id} and change the price unit from 5 to 10000 and expect the API to return a 200/OK and JSON data that looks like this:
```json
{
   "name": "t-shirt",
   "description": "this is a store t-shirt",
   "price": 10000
}
```
If we call our endpoint instead as POST /items/{id} with a negative noninteger unit we would expect to get a 404/Not Found and No items added JSON data.

# Use Case 18: Delete Item
## delete item
- Function Name: deleteItem(Long id)
- Route: DELETE /items/{id}
- Brief Description: This is only accessible by staff. This endpoint deletes an item with a given id.
If the Wolf Cafe already contains the following items:

```json
{
   "name": "t-shirt",
   "description": "this is a store t-shirt",
   "price": 10000

   "name": "pants",
   "description": "this is a store pants",
   "price": 200
}
```
And we make a request, DELETE /items/2 We would expect the Items saved in the Wolf Cafe to be updated to:
```json
{
   "name": "t-shirt",
   "description": "this is a store t-shirt",
   "price": 10000
}
```
DELETE route should typically return the object that was deleted/updated, so we would also expect the API to return a 200/OK and the same JSON shown directly above.

# Use Case 19: Pickup Order
- Note: This endpoint is only accessible by customers.
- Function Name: pickupOrder(Long id)
- Route: POST /orders/{id}/pickup
- Brief Description: This endpoint changes the status of the order with the given id from Ready to PickedUp.
If we are to call POST /orders/{3}/pickup, we would expect a 200/OK JSON data response.
Where if we were to call GET/orders/ the id 3 order number would not be there.

If there no order id such as 3 when called a 404/NOT Found JSON data should be expected with a No order found.

# Use Case 20: Manage Roles
- Function Name: updateUser(Long id)
- Route: PUT /users/id
- Brief Description: This is only accessible by admin. This edits a user in the system with the given id
- Data: 
We would call our endpoint PUT /users/{id} and change the user's role from barista to manager. and get a 200/OK response code
```json
{
   "name": "Bob"
   "Username": "bob1",
   "email": "bob@ncsu.edu",
   "password": ,
   "user role": "barista"
}
```
After
```json
{
   "name": "Bob"
   "Username": "bob1",
   "email": "bob@ncsu.edu",
   "password": ,
   "user role": "manager"
}
```
If we call our endpoint instead as PUT /items/{id} with an unknown role, or leave it as blank, we would expect to get a 404/Not Found and No user changed JSON data.

# Use Case 21: Order History
- Function Name: getAllOrders()
- Route: GET /Orders/
- Brief Description: This is only accessible by staff. This gets all orders (present and past orders)
- Data: 
We would call our endpoint GET /Orders to view all the present and past orders , and get a success 200/OK response 

If we call our endpoint instead as GET /items/{id} as a non-staff member, we would expect to get a 404/Not Found and No orders retrieved JSON data.

