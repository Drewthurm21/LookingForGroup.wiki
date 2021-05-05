# **Backend**

## **Auth**
##### GET
      */api/auth/logout   -   log out current user
      */api/auth/unauthorized   -   handle errors on auth failure

##### POST
      */api/auth/login   -   authorize current user
      */api/auth/signup   -   authenticate a new user

## **Users**
##### Get
      */api/users/  -   get all users
      */api/users/<int:uid>   -   get user by user_id
      */api/users/<int:uid>/events   -   get events hosted by a user.
      */api/users/<int:uid>/registrations   -   get user registrations by user_id.
      
##### PATCH / *DELETE
      /api/users/<int:id>   -   update or delete a user record


## **Events**
##### GET
      */api/events/   -   get all events
      */api/events/<int:eid>   -   get single event by event_id
      /api/events/<int:eid>/comments/   -   get comments on an event event_id

##### POST
      /api/events   -   post a new event

##### PATCH / DELETE
      /api/events   -   update or delete an event


## **Registration**
##### GET
      /api/registrations   -   get all registrations


##### POST
      /api/registration   -   register a user for an event

##### DELETE
      /api/registration/<int:rid>   -   drop a user from event registry

## **Categories**
##### GET
      /api/categories/   -   get categories
      /api/categories/<int:cid>   -   get category by category_id
      /api/categories/<int:cid>/events   -   get all events in a category

##### POST
      /api/comments/<int:cid>/<int:eid>   -   post user comment on event page

##### PATCH / DELETE
      /api/comments/<int:cid>/   -   edit or delete a comment