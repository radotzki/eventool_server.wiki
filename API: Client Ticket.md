```  	
GET    http://eventool.herokuapp.com/api/v1/clients/:client_id/tickets
```
*   	**Description:** Returns all tickets for specific client.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
POST   http://eventool.herokuapp.com/api/v1/clients/:client_id/tickets
```
*   	**Description:** Create a new ticket for specific client. 
                    <br> Requires: event_id, event_price_id. 
                    <br> Optionals: reason.
*   	**Permission:** Producer, Promoter (Production dependency).

```  	
GET    http://eventool.herokuapp.com/api/v1/clients/:client_id/tickets/:id
```
*   	**Description:** Returns a ticket for a client.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/clients/:client_id/tickets/:id
```
*   	**Description:** Update a ticket. 
                     <br>Optionals: event_id, event_price_id, reason.
*   	**Permission:** Producer. Promoter can update only his tickets. (Production dependency).

```  	
DELETE http://eventool.herokuapp.com/api/v1/clients/:client_id/tickets/:id
```
*   	**Description:** Delete a ticket.
*   	**Permission:** Producer. Promoter can delete only his tickets. (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/clients/:client_id/tickets/:id/checkin
```
*   	**Description:** Checkin a client to an event. (Mark client as arrived)
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/clients/:client_id/tickets/:id/change_price
```
*   	**Description:** Change price for ticket (update)
*   	**Permission:** Producer. Promoter only his tickets. 