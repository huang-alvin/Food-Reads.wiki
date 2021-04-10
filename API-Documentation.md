# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Shelves

* A logged in user may add a Book to one of their Shelves with visible confirmation without causing a refresh/redirect.

  * `POST /shelf`

## Reviews

* A logged in user may add a Review to a Book while on the Book page with visible confirmation without causing a refresh/redirect.

  * `POST /reviews`

## Comments

* A logged in user may add a Comment on a Books page with visible confirmation without causing a refresh/redirect.

  * `POST /comments`