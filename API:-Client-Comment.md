```  	
GET    http://eventool.herokuapp.com/api/v1/clients/:client_id/comments
```
*   	**Description:** Returns all comments for specific client.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
POST   http://eventool.herokuapp.com/api/v1/clients/:client_id/comments
```
*   	**Description:** Create new comment to a client. 
                    <br> Requires: comment.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
GET    http://eventool.herokuapp.com/api/v1/clients/:client_id/comments/:id
```
*   	**Description:** Returns a specific comment on specific client.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
PUT    http://eventool.herokuapp.com/api/v1/clients/:client_id/comments/:id
```
*   	**Description:** Update a comment. 
                     <br>Optionals: comment.
*   	**Permission:** Producer, Promoter, Cashier (Production dependency).

```  	
DELETE http://eventool.herokuapp.com/api/v1/clients/:client_id/comments/:id
```
*   	**Description:** Delete a comment.
*   	**Permission:** Producer, Promoter (Production dependency).