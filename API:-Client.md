<table >
<tr>
  <th>Resource</th>
  <th>Description</th> 
  <th>Permission</th>
</tr>

<tr>
  <td>
  	GET    /api/v1/clients
  </td>
  <td>
  	Returns all clients from logged in user's production
  </td> 
  <td>
  	Producer, Promoter, Cashier. 
  	<br>Production dependency.
  </td>
</tr>

<tr>
  <td>
  	POST   /api/v1/clients
  </td>
  <td>
  	Create a new client under logged in user's production.
  	<br>Requires: first_name, last_name, gender.
  	<br>Optionals: phone_number, birthdate, city.
  </td> 
  <td>
  	Producer, Promoter. 
  	<br>Production dependency.
  </td>
</tr>

<tr>
  <td>
  	GET    /api/v1/clients/:id
  </td>
  <td>
  	Returns specific client.
  </td> 
  <td>
  	Producer, Promoter, Cashier. 
  	<br>Production dependency.
  </td>
</tr>

<tr>
  <td>
  	PUT    /api/v1/clients/:id
  </td>
  <td>
  	Update a client. 
  	<br>Optionals: first_name, last_name, gender, phone_number, birthdate, city.
  </td> 
  <td>
  	Producer. 
  	<br>Promoter and Cashier can only update themself.
  </td>
</tr>

<tr>
  <td>
  	DELETE /api/v1/clients/:id
  </td>
  <td>
  	Delete a client.
  </td> 
  <td>
  	Producer, Promoter.
  	<br>Production dependency.
  </td>
</tr>

<tr>
  <td>
  	GET    /api/v1/clients/search
  </td>
  <td>
  	Search a client by name or phone number.
  </td> 
  <td>
  	Producer, Promoter, Cashier.
  	<br>Production dependency.
  </td>
</tr>

</table>