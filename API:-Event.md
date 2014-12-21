```  	
GET    http://eventool.herokuapp.com/api/v1/events
```
*   	**Description:** Returns all events.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
POST   http://eventool.herokuapp.com/api/v1/events
```
*   	**Description:** Create a new event. 
                    <br> Requires: name, when.
*   	**Permission:** Producer (Production dependency).

```  	
GET    http://eventool.herokuapp.com/api/v1/events/:id
```
*   	**Description:** Returns a specific event.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/events/:id
```
*   	**Description:** Update an event. 
                     <br>Optionals: name, when.
*   	**Permission:** Producer (Production dependency).

```  	
DELETE http://eventool.herokuapp.com/api/v1/events/:id
```
*   	**Description:** Delete an event.
*   	**Permission:** Producer (Production dependency).

```  	
GET    http://eventool.herokuapp.com/api/v1/events/:id/tickets
```
*   	**Description:** Returns all tickets for specific event. 
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
GET    /api/v1/events/upcoming
```
*   	**Description:** Returns all upcoming events with prices 
*   	**Permission:** Producer, Promoter (Production dependency).