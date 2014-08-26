```  	
POST   http://eventool.herokuapp.com/api/v1/login
```
*   	**Description:** Check user authentication and return a token if user authenticate. 
                    <br> Requires: email, password. 
*   	**Permission:** Guest.

```
GET    http://eventool.herokuapp.com/api/v1/current_user
```
*   	**Description:** Returns current user. 
*   	**Permission:** Producer, Promoter, Cashier.