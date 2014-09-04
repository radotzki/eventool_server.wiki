```  	
GET    http://eventool.herokuapp.com/api/v1/users
```
*   	**Description:** Return all users from logged in user's production.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).


```  	
POST   http://eventool.herokuapp.com/api/v1/users
```
*   	**Description:** Create a new user.
  	             <br>Requires: production_id, first_name, last_name, email, password, role.
              	     <br>Optionals: phone_number.
*   	**Permission:** Guest.

```  	
GET    http://eventool.herokuapp.com/api/v1/users/:id
```
*   	**Description:** Returns a specific user.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/users/:id
```
*   	**Description:** Update a user. 
                     <br>Optionals: first_name, last_name, email, password, phone_number.
*   	**Permission:** Producer (Production dependency).
                    <br>Promoter and Cashier can only update themself.

```  	
DELETE http://eventool.herokuapp.com/api/v1/users/:id
```
*   	**Description:** Delete a user.
*   	**Permission:** Producer (Production dependency).

```  	
GET    http://eventool.herokuapp.com/api/v1/users/:id/tickets
```  	
*   	**Description:** Returns all tickets that the user registered.
*   	**Permission:** Producer. Promoter can see only his tickets (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/users/:id/unlock
```  	
*   	**Description:** Unlock a user account.
*   	**Permission:** Producer (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/users/:id/lock
```  	
*   	**Description:** Lock a user account.
*   	**Permission:** Producer (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/users/:id/change_role
```  	
*   	**Description:** Change user's role.
                     <br>Requires: role.
*   	**Permission:** Producer (Production dependency).