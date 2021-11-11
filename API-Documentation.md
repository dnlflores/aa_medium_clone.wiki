#API-routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Shorts

* A logged in user can delete a short they created without causing the page to refresh or redirect

   * `DELETE /shorts/:id`

## Comments

* A logged in user can create, update, or delete a comment they created without causing the page to refresh or redirect

   * `POST /comments/:id`
   * `PUT/PATCH /comments/:id`
   * `DELETE /comments/:id`

## Likes

* A logged in user can Like or Unlike a short with visible confirmation without causing a refresh/redirect.

   * `POST /shorts/:id`
   * `DELETE /shorts/:id`

## Follows

* A logged in user can Follow or Un-follow a user with visible confirmation without causing a refresh/redirect.

   * `POST /users/:id`
   * `DELETE /users/:id`