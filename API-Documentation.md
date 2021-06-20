# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Comments
* A logged in user may delete one of their own comments, removing it from the list of visible Reviews without causing a refresh/redirect.
  * `DELETE /api/videos/:id/comments`
* A logged in user may comment on a video without causing a refresh/redirect.
  * `POST /api/videos/:id/comments`

## Videos
* A logged in user may delete one of their own videos, removing it from the list of videos in their playlist without causing a refresh/redirect.
  * `DELETE /api/users/:id`
* A logged in user may upload a video to their librray without causing a refresh/redirect
  * `POST /api/users/:id`

## Users
* A logged in user may upload a profile picture.
  * `POST /api/users/:id`
* A logged in user may update a profile picture.
  * `PUT /api/users/:id`