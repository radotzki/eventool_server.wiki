<table >
<tr>
  <th>Resource</th>
  <th>Description</th> 
  <th>Permission</th>
</tr>

<tr>
  <td>
  	GET    /api/v1/users
  </td>
  <td>
  	Return all users from logged in user's production
  </td> 
  <td>
  	Producer, Promoter, Cashier. 
  	<br>Production dependency.
  </td>
</tr>

<tr>
  <td>
  	POST   /api/v1/users
  </td>
  <td>
  	Create a new user under logged in user's production.
  	<br>Requires: production_id, first_name, last_name, email, password, role. 
  	<br>Optionals: phone_number
  </td> 
  <td>
  	Guest
  </td>
</tr>

<tr>
  <td>
  	GET    /api/v1/users/:id
  </td>
  <td>
  	Returns specific user
  </td> 
  <td>
  	Producer, Promoter, Cashier. 
  	<br>Production dependency.
  </td>
</tr>

<tr>
  <td>
  	PUT    /api/v1/users/:id
  </td>
  <td>
  	Update a user. 
  	<br>Optionals: first_name, last_name, email, password, role, phone_number, lock
  </td> 
  <td>
  	Producer. 
  	<br>Promoter and Cashier can only update themself.
  </td>
</tr>

<tr>
  <td>
  	DELETE /api/v1/users/:id
  </td>
  <td>
  	Delete a user
  </td> 
  <td>
  	Producer.
  	<br>Production dependency.
  </td>
</tr>

</table>