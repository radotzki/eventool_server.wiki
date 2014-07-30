```  	
GET    http://eventool.herokuapp.com/api/v1/events/:event_id/prices
```
*   	**Description:** Returns all prices for a specific event.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
POST   http://eventool.herokuapp.com/api/v1/events/:event_id/prices
```
*   	**Description:** Create a new price for specific event. 
                    <br> Requires: price.
*   	**Permission:** Producer (Production dependency).

```  	
GET    http://eventool.herokuapp.com/api/v1/events/:event_id/prices/:id
```
*   	**Description:** Returns a price for an event.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/events/:event_id/prices/:id
```
*   	**Description:** Update a price. 
                     <br>Optionals: price.
*   	**Permission:** Producer (Production dependency).

```  	
DELETE http://eventool.herokuapp.com/api/v1/events/:event_id/prices/:id
```
*   	**Description:** Delete a price.
*   	**Permission:** Producer (Production dependency).
