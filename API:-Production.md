```
GET http://eventool.herokuapp.com/api/v1/productions
```
*   	**Description:** Returns all productions.
*   	**Permission:** Producer, Promoter, Cashier.

```
POST http://eventool.herokuapp.com/api/v1/productions
```
*   	**Description:** Create a new production.
                    <br> Requires: name. 
*   	**Permission:** Guest.

```
GET    http://eventool.herokuapp.com/api/v1/productions/:id
```
*   	**Description:** Returns a specific production.
*   	**Permission:** Producer, Promoter, Cashier.

```
PUT http://eventool.herokuapp.com/api/v1/productions/:id
```
*   	**Description:** Update a production. 
                     <br>Optionals: name.
*   	**Permission:** Producer can update his production.

```
DELETE http://eventool.herokuapp.com/api/v1/productions/:id
```
*   	**Description:** Delete a production.
*   	**Permission:** Producer can delete his production.
