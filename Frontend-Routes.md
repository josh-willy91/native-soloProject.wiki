# User-facing Routes
---
## `/login`
### Log-in Page
This page displays a log in form
 - `GET /login`
 - `POST /login`
---
## `/signup`
### Sign Up Page
Will display a signup form.
 - `GET /signup`
 - `POST /signup`

---
## `/`
### Landing Page
This page will display all the various group events, as well as a navigation bar with login/signup or logout buttons. Members will have access to join a groups or RSVP an event.
 - `GET /`
---
## `/user/:id`
### User Profile Page
Will display user's profile which includes any groups they joined or RSVP events.
 - `GET /user/:id`
 ---
## `/group/:id`
### Group Description Page
Will display the group's description of what type of events they will host, a calendar which shows all upcoming events, and other general group information.
 - `GET /group/:id`
 - `POST /group/:id/event/:id`
 - `PUT /group/:id/event/:id`
 - `DELETE /group/:id/event/:id`

## `/events/:id`
### Will display a specific events details
Will display an event's details and the group hosting that event.
- `GET /events/:id`
- `POST /events/:id`
- `PUT /events/:id`
- `DELETE /events/:id`
