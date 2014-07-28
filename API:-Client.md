```  	
GET    /api/v1/clients
```
*   	**Description:** Returns all clients from logged in user's production.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
POST   /api/v1/clients
```
*   	**Description:** Create a new client under logged in user's production. 
                    <br> Requires: first_name, last_name, gender. 
                    <br> Optionals: phone_number, birthdate, city.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
GET    /api/v1/clients/:id
```
*   	**Description:** Returns a specific client.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
PUT    /api/v1/clients/:id
```
*   	**Description:** Update a client. 
                     <br>Optionals: first_name, last_name, gender, phone_number, birthdate, city.
*   	**Permission:** Producer, Promoter (Production dependency).

```  	
DELETE /api/v1/clients/:id
```
*   	**Description:** Delete a client.
*   	**Permission:** Producer, Promoter (Production dependency).

```  	
GET    /api/v1/clients/search
```
*   	**Description:** Search a client by name or phone number.
                    <br> Requires: search_param. 
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).