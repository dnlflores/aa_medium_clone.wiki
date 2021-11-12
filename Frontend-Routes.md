# User-facing routes 


## `/`

Navbar has the following links/buttons, and appears on every page. This page displays the feed (top ten most relevant shorts). There is a button to create a new short. Each short has a link to creator, comment, and like button if that user is logged in. It has a delete button if the short is owned by the signed in user.

* `GET /`
* `POST /shorts`
* `DELETE /shorts/:id`
* `POST /shorts/:id/comments`
* `PUT /comments/:id`
* `DELETE /comments/:id`
* `POST /shorts/:id/likes`
* `DELETE /likes/:id`

## `/login`

### Log in page

This page displays a log in form
* `GET /login`
* `POST /login`

## `/signup`

### Sign up page

This page displays a signup form
* `GET /signup`
* `POST /signup`

## `/users/:id`

### Profile page

This page displays a users profile page and allows other users to follow them if they are logged in.
* `POST /users/:id/follows`
* `DELETE /follows/:id`

## `/shorts`

### Create short page

This page allows a signed in user to create a new short. There is a submit and cancel button.

* `POST /shorts`

## `/shorts/:id`

### Short page

This displays a shorts page with the shorts contents and the comments and likes
* `DELETE /shorts/:id`
* `POST /shorts/:id/comments`
* `PUT /comments/:id`
* `DELETE /comments/:id`
* `POST /shorts/:id/likes`
* `DELETE /likes/:id`

## `shorts/:id/comments`

### Create comments page

This page allows a signed in user to create a new comment. There is a submit and cancel button.
* `POST /shorts/:id/comments`
