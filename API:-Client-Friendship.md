```  	
GET    http://eventool.herokuapp.com/api/v1/clients/:client_id/friends
```
*   	**Description:** Return client's friends.
*   	**Permission:** Producer, Promoter (Production dependency).

```  	
GET    http://eventool.herokuapp.com/api/v1/clients/:client_id/friends/count
```
*   	**Description:** Return client's friends count.
*   	**Permission:** Producer, Promoter, cashier (Production dependency).

```  	
POST   http://eventool.herokuapp.com/api/v1/clients/:client_id/friends
```
*   	**Description:** Create a new frindships between two clients. 
                    <br> Requires: client_two_id.
*   	**Permission:** Producer, Promoter (Production dependency).

```  	
DELETE http://eventool.herokuapp.com/api/v1/clients/:client_id/friends/:id
```
*   	**Description:** Delete a friendship between two clients.
*   	**Permission:** Producer, Promoter (Production dependency).
