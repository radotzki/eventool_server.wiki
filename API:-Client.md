```  	
GET    http://eventool.herokuapp.com/api/v1/clients
```
*   	**Description:** Returns all clients from logged in user's production.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
POST   http://eventool.herokuapp.com/api/v1/clients
```
*   	**Description:** Create a new client under logged in user's production. 
                    <br> Requires: first_name, last_name, gender. 
                    <br> Optionals: phone_number, birthdate, city.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
GET    http://eventool.herokuapp.com/api/v1/clients/:id
```
*   	**Description:** Returns a specific client.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/clients/:id
```
*   	**Description:** Update a client. 
                     <br>Optionals: first_name, last_name, gender, phone_number, birthdate, city.
*   	**Permission:** Producer, Promoter (Production dependency).

```  	
DELETE http://eventool.herokuapp.com/api/v1/clients/:id
```
*   	**Description:** Delete a client.
*   	**Permission:** Producer, Promoter (Production dependency).

```  	
GET    http://eventool.herokuapp.com/api/v1/clients/search
```
*   	**Description:** Search a client by name or phone number.
                    <br> Requires: search_param. 
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```
GET    /api/v1/clients/:id/in_event/:event_id
```
*   	**Description:** Return true if client is checked in to event.
                    <br> Requires: event_id. 
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).