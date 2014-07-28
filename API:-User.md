### `  	GET    /api/v1/users`
*   	**Description:** Return all users from logged in user's production.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

### `  	POST   /api/v1/users`
*   	**Description:** Create a new user under logged in user's production.
  	             <br>Requires: production_id, first_name, last_name, email, password, role. 
              	     <br>Optionals: phone_number.
*   	**Permission:** Guest.

### `  	GET    /api/v1/users/:id`
*   	**Description:** Returns a specific user.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

### `  	PUT    /api/v1/users/:id`
*   	**Description:** Update a user. 
                     <br>Optionals: first_name, last_name, email, password, role, phone_number, lock.
*   	**Permission:** Producer (Production dependency).
                    <br>Promoter and Cashier can only update themself.

### `  	DELETE /api/v1/users/:id`
*   	**Description:** Delete a user.
*   	**Permission:** Producer (Production dependency).
