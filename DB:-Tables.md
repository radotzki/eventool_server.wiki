## Productions
Description:
* Store the production that register to the application.
* Each production represent one unique company that does not connect to other productions.
* One production equal to one business client.

Relations:
* production has many users 
* production has many clients 
* production has many events 


## Users
Description:
* Store the users of the application. 
* User can be Producer, Promoter or Cashier. 
* Each user belongs to one production.
* Producer need to confirm new users, and change ‘lock’ attribute to ‘false’.

Relations:
* user belongs to production
* user has many comments 
* user has many events 
* user has many client_friendships 
* user has many tickets


## Clients:
Description:
* Store the clients of the productions. 
* Each client linked to one production.
* Client is a human who come to production’s events.

Relations:
* client belongs to production
* client has many comments 
* client has many friends
* client has many tickets 


## Events:
Description:
* Store all events for all production.
* Each event linked to one production.

Relations:
* event belongs to creator (user)
* event belongs to production
* event has many prices 
* event has many tickets


## Client_comments:
Description:
* Store comments about clients.
* Users can add comments about each client.

Relations:
* client_comment belongs to user
* client_comment belongs to client


## Client_friendships:
Description:
* Store friendships between clients.
* User can decide to connect between two 
* clients if they are friends of each other.
* That can help to Promoters in their job.

Relations:
* client_friendship belongs to user
* client_friendship belongs to client_one
* client_friendship belongs to client_two


## Event_prices:
Description:
* Store the prices for each event.
* User that create an event can 
* decide the prices for the event.

Relations:
* event_price belongs to event
* event_price has many tickets

 
## Tickets:
Description:
* Store all tickets for all events.
* Many Users can register ticket to same Client to same event.

Relations:
* ticket belongs to promoter
* ticket belongs to cashier
* ticket belongs to client
* ticket belongs to event
* ticket belongs to price