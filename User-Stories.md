# Users
## Sign Up
- As an unregistered and unauthorized user I want to be able to sign up for the website via a sign-up form.
    - When I'm on the `/signup` page:
        - I would like to use a form to sign up for an account using my name, email address, username, and password.
        - Upon successful form submission I'd like to be logged in to the site and redirected to the subscription options page.
    - When I enter invalid data on the sign-up form
        - I would like to be informed of what data was incorrect and repopulate my form with the valid data I've already entered (Not the password).
            - So that I can try again without having to re-enter all of the data.

## Log In
- As a registered and unauthorized user I want to be able to log in to the website via a log-in form.
    - When I'm on the `/login` page:
        - I would like to be able to enter my email and password into a form.
        - I would like to be redirected to the video tutorials page upon successful submission of the log-in form.
            - So that I can view all video tutorials available to me through my subscription.
    - When I enter invalid data on the log-in form:
        - I would like to be notified of what data was invalid and I want the form to repopulate the valid data I've already entered (Not the password).
            - So that I don't have to re-enter things that were correct.

## Log Out
- As a registered and authorized user I want to be able to log out of the website via a button in the navbar.
    - While on any page of the site:
        - I would like to be able to click a button to log out and be redirected to the splash page.
            - So that I can protect my privacy and keep my information secure.

## Subscriptions
- As a registered and authorized user I want to be able to subscribe to an available tier.
    - While on the splash page of the site:
        - I would like to be able to click a button to subscribe to a tier and be redirected to the tutorials page,
            - So that I can have access to the features on the site available to me through my chosen subscription tier.

## Demo User
### Regular Demo User
- As an unregistered and unauthorized user I would like to easily find a button to allow me to visit the site as a guest without signing up or logging in.
    - While on the `/login` or `/signup` page of the site:
        - I can click on Demo User button to log in and access the site as a normal user.
            - So that I can test the site without entering any credentials.

### Demo Super User
- As an unregistered and unauthorized user I would like to easily find a button to allow me to visit the site as a super user without signing up or logging in.
    - While on the `/login` or `/signup` page of the site:
        - I can click on Demo Content Creator button to log in and access the site as a super user.
            - So that I can test the site without entering any credentials.


# Video Tutorials
## Create
- As a logged in super user, I want to be able to create my video tutorials.
    - When I'm on the `/tutorials` page:
        - I can click the "Create Tutorial" button,
            - So that I can create my own video tutorial.

## Read
- As a logged in user or super user, I want to be able to view all video tutorials available through my chosen subscription tier.
    - When I'm on the `/tutorials` page:
        - I can view  all video tutorials available through my chosen subscription tier.

## Update
- As a logged in super user, I want to be able to edit a video tutorial I made.
    - When I'm on the `/tutorials/:id` page:
        - I can click the "Edit" button.
            - So that I can revise the details of my video tutorial post.

## Delete
- As a logged in super user, I want to be able to delete a video tutorial that I made.
    - When I'm on the `/tutorials/:id` page:
        - I can click the "Delete" button.
            - So that I can remove the video tutorial I made.


# Comments
## Create
- As a logged in user or super user, I want to be able to create a comment on any video tutorial available to me through my chosen subscription tier.
    - When I'm on the `/tutorials/:id` page:
        - I can click the comment input box,
            - So that I can leave a comment on the video tutorial.
## Read
- As a logged in user or super user, I want to be able to view all the comments for video tutorials available to me through my chosen subscription tier.
    - When I'm on the `/tutorials/:id` page:
        - I can view all the comments left by all other users on video tutorials available to me through my chosen subscription tier.

## Update
- As a logged in user or super user, I want to be able to update any comments I have left on video tutorials available to me through my chosen subscription tier.
    - Wile on the `/tutorials/:id` page:
        - I want to be able to select the "Edit" button,
            - So that I can update the comment.

## Delete
- As a logged in user, I want to be able to delete any comments I have left on video tutorials available to me through my chosen subscription tier.
    - When I'm on the `/tutorials/:id` page:
        - I can click the "Delete" button,
            - So that I can delete the comment off of the video tutorial.


# Likes
## Create
- As a logged in user, I want to be able to create likes on video tutorials available to me through my chosen subscription tier.
    - When I'm on the `/tutorials` or `/tutorials/:id` page:
        - I can click the "Like" button,
            - So that I can create a like for the video tutorial.

## Read
- As a logged in user, I want to be able to read all of my liked video tutorials.
    - When I'm on the `/tutorials` page:
        - I can click the "Liked" button,
            - So that I can view all the video tutorials that I have liked.

## Delete
- As a logged in user, I want to be able to delete my like on a video tutorial.
    - When I'm on the `/tutorials` or `/tutorials/:id` page:
        - I can click the "Unlike" button.
            - So that I can remove my like for that video tutorial.


# Filter Tags
## Create
- As a logged in super user, I want to be able to create tags to add to my video tutorials.
    - When I'm creating a video tutorial on the `/tutorials` page:
        - I can create specific tags,
            - So that users can view the video tutorials filtered by tags.

## Read
- As a logged in user, I want to be able to view all video tutorials available to me through my chosen subscription tier filtered by my specified tags.
    - When I'm on the `/tutorials` page:
        - I can choose tags,
            - So that I can view all of the video tutorials available to me through my chosen subscription tier filtered by the specified tags.

## Delete
- As a logged in super user, I want to be able to delete a tag off of a video tutorial.
    - When I'm on the `/tutorials/:id` page:
        - I can click the "Edit" button.
            - So that I can remove any tags from a video tutorial.

# Search by Video Tutorial
## Read
- As a logged in user, I want to be able to search video tutorials available to me through my chosen subscription tier filtered by a specific video title.
    - When I'm on the `/tutorials` page:
        - I can type a specific video tutorial title in the search bar,
            - So that I can view all video tutorials available to me through my chosen subscription tier by that specified title.