This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Video Tutorials
- A logged-in super user may create a video tutorial, as well as update or delete any video tutorial they created.
    - POST `/api/tutorials`
    - PUT `/api/tutorials/:id`
    - DELETE `/api/events/:id`


## Comments
- A logged-in user may create a comment, as well as update or delete any comment they have created.
  - POST `/api/tutorials/:id/comments`
  - PUT `/api/comments/:id`
  - DELETE `/api/comments/:id`


## Likes
- A logged-in user may like or unlike any video tutorial they have access to through their subscription.
  - POST `/api/tutorials/:id/likes`
  - DELETE `/api/likes/:id/`