## `/login`
### Login page
This page displays a login form.
* `GET /login`
* `POST /login`

## `/signup`
### Sign up page
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## `/`
### Home page
This page is the splash page for the site. It includes a navigation bar with login/signup buttons if they are not logged in, a log out button if they are logged in but not subscribed, and a log out button and tutorials button if they are logged in and subscribed. If a user is logged in but not subscribed, the tier options will be displayed on the page.
* `GET /`

## `/tutorials`
### Video tutorials page
This page displays all the video tutorials. Logged in users can view all of the video tutorials available to them through their chosen subscription tier. Logged in users can click the video tutorial card to be redirected to the specific video tutorial page. Logged in super users can click the "Create Tutorial" button to create a new video tutorial.
* `GET /tutorials`

## `/tutorials/:id`
### Specific video tutorial page
This page displays the details of the video tutorial including the videos title, description, and comments section. Logged in super users can update or delete the video tutorial. Logged in users can leave a comment on the video. Logged in user can click the like/ unlike button to like/unlike the video.
* `GET /tutorials/:id`

## `/account/:id`
### User profile page
This page displays the logged in user's information they provided upon signup as well as their subscription information. The user may choose to update any information on this page.
* `GET /user/:id`

## `/about-us`
### About us page
This page displays information about Follow Focus, it's creators, and their mission.
* `GET /about-us`