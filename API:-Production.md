<table style="width:300px">
<tr>
  <th>Resource</th>
  <th>Description</th> 
  <th>Permission</th>
</tr>

<tr>
  <td>
  	GET /api/v1/productions
  </td>
  <td>
  	Returns all productions
  </td> 
  <td>
  	Producer, Promoter, Cashier
  </td>
</tr>

<tr>
  <td>
  	POST /api/v1/productions
  </td>
  <td>
  	Create a new production. Requires: name
  </td> 
  <td>
  	Producer
  </td>
</tr>

<tr>
  <td>
  	GET    /api/v1/productions/:id
  </td>
  <td>
  	Returns specific production
  </td> 
  <td>
  	Producer, Promoter, Cashier
  </td>
</tr>

<tr>
  <td>
  	PUT /api/v1/productions/:id
  </td>
  <td>
  	Update a production. 
        <br>Optionals: name
  </td> 
  <td>
  	Producer can update his production
  </td>
</tr>

<tr>
  <td>
  	DELETE /api/v1/productions/:id
  </td>
  <td>
  	Delete a production.
  </td> 
  <td>
  	Producer can delete his production
  </td>
</tr>

</table>