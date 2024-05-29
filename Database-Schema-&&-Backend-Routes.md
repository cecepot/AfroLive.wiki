![database schema](https://res.cloudinary.com/dv9oyy79u/image/upload/v1717005140/Untitled_5_rprsde.png)

## Backend Routes
***

> Users
- GET /api/users/ - Returns the information for all users
- GET /api/users/:id - Returns the information for one user

> Sessions
- GET /api/auth/ - Returns the information for the logged in user
- POST /api/auth/signup - Signs a new user up
- POST /api/auth/login - Logs in a user
- DELETE /api/auth/ - Logs out a user

> Events
- GET /api/events/ - Returns the information for all events
- GET /api/events/:id - Returns the information for one event
- POST /api/events/ - Creates a new event
- PUT /api/events/:id - Updates an existing event
- DELETE /api/events/:id - Deletes an event
- GET /api/:eventId/artists/ - Returns all artists for a specific event
- POST /api/:eventId/artists/ - Creates a new artist for a specific event
- PUT /api/:eventId/artists/:id - Updates an existing artist for a specific event
- DELETE /api/:eventId/artists/:id - Deletes an artist for a specific event

> Tickets
- GET /api/tickets/ - Returns the information for all tickets
- GET /api/tickets/:id - Returns the information for one ticket
- POST /api/tickets/ - Creates a new ticket
- PUT /api/tickets/:id - Updates an existing ticket
- DELETE /api/tickets/:id - Deletes a ticket

> Favorites
- GET /api/users/:id/favorites - Returns all favorites of the user with the specified ID
- GET /api/favorites/:id - Returns the information for one favorite
- POST /api/favorites/ - Creates a new favorite
- DELETE /api/favorites/:id - Deletes a favorite

> Notifications
- GET /api/notifications/ - Returns the information for all notifications
- GET /api/notifications/:id - Returns the information for one notification
- POST /api/notifications/ - Creates a new notification
- PUT /api/notifications/:id - Updates an existing notification
- DELETE /api/notifications/:id - Deletes a notification

