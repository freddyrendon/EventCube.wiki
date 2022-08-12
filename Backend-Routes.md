# Backend Routes 

## HTML
> * `GET/StaticPagesController#root`

# API Endpoints

## Users
> * `POST /api/users/:id` - sign up 
> * `GET /api/users/:id` - show user
> * `PATCH /api/users/:id` - update user information
> * `DELETE /api/users/:id` - delete user account

## Session 
> * `POST /api/session` - log in 
> * `DELETE /api/session` - log out 

## Events 
> * `GET /api/events` - return all events 
> * `GET /api/events/:id` - displays specific event
> * `POST /api/events` - create event
> * `PATCH /api/events/:id` - update event 
> * `DELETE /api/events/:id` - remove event

## Registration 
> * `GET /api/users/:user_id/registration` - return all registered events for specific user
> * `POST /api/events/:event_id/registration` - register for event
> * `DELETE /api/registration/:id` - delete registration


## Likes
> * `GET /api/users/:id/like` - display like events for current user
> * `POST /api/events/:event_id/like` - like an event
> * `DELETE /api/like/:id` - delete a like event




  