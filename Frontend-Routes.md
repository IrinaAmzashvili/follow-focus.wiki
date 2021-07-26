# User-facing routes

## `/login`
### Login page
This page displays a login form
* `GET /login`
* `POST /login`

## `/signup`
### Sign up page
This page displays a signup form
* `GET /signup`
* `POST /signup`

## `/`
### Home page
This page is splash page for any users, and includes a navigation bar with login/signup button if they are not logged in and a logged out and tutorials button if they are already logged in.
* `GET /`

## `/tutorials`
### Clubs page
This page displays all the video tutorials, logged in users can view all of the video tutorials available to them through their chosen subscription tier. Logged in users can click the video tutorial card to be redirected to the specific video tutorial page. Logged in super users can click the "Create Tutorial" button to create a new video tutorial.
* `GET /tutorials`

## `/tutorials/:id`
### Specific video tutorial page
This page displays the details of the video tutorial including the videos name, description, and comments section. Logged in super users can update or delete the video tutorial. Logged in user can leave a comment on the video. Logged in user can click the like/ unlike button to like/unlike the video.
* `GET /tutorials/:id`

## `/account/:id`
### User profile page
This page displays the logged in user's information they provided upon signup as well as the tier they are subscribed to. The user may choose to update any information on this page.
* `GET /user/:id`

## `/about-us`
### About us page
This page displays information about Follow Focus, it's creators, and their mission.
* `GET /about-us`
