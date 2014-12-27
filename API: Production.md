```
GET /api/v1/productions
```
*   	**Description:** Returns all productions.
*   	**Permission:** Producer, Promoter, Cashier.

```
POST /api/v1/productions
```
*   	**Description:** Create a new production and a producer.
                    <br> Requires: name, first_name, last_name, email, password. 
                    <br> Optional: phone_number.
*   	**Permission:** Guest.

```
GET    /api/v1/productions/:id
```
*   	**Description:** Returns a specific production.
*   	**Permission:** Producer, Promoter, Cashier.

```
PUT /api/v1/productions/:id
```
*   	**Description:** Update a production. 
                     <br>Optionals: name.
*   	**Permission:** Producer can update his production.

```
DELETE /api/v1/productions/:id
```
*   	**Description:** Delete a production.
*   	**Permission:** Producer can delete his production.
