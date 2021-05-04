# **Backend**

## **Auth**
##### GET
      /api/auth/logout   -   log out current user
      /api/auth/unauthorized   -   handle errors on auth failure

##### POST
      /api/auth/login   -   authorize current user
      /api/auth/signup   -   authenticate a new user

## **Users**
##### Get
      /api/user   -   get current user info
      /api/user/<int:uid>/events   -   get events hosted by a user.
      /api/user/<int:uid>/registrations   -   get user registrations by user_id.

##### PATCH / DELETE
      /api/user/<int:id>   -   update or delete a user record


## **Events**
##### GET
      /api/events/   -   get all events
      /api/events/<int:eid>   -   get single event by event_id
      /api/events/<int:eid>/<int:cid>   -   get events by category

##### POST
      /api/events   -   post a new event

##### PATCH / DELETE
      /api/events   -   update or delete an event


## **Registration**
##### GET
      /api/registration   -   get registrations


##### POST
      /api/registration   -   register a user for an event

##### DELETE
      /api/registration/<int:rid>   -   drop a user from event registry

## **Comments**
##### GET
      /api/comments/<int:eid>   -   get comments by event_id
      /api/comments/<int:uid>   -   get comments by user_id

##### POST
      /api/comments/<int:uid>/<int:eid>   -   post user comment on event page

##### PATCH / DELETE
      /api/comments/<int:uid>/<int:eid>   -   edit or delete a comment