## `/session`
* `GET /` - Restores session user
* `POST /` - Login route
* `DELETE /` - Logout route

## `/users`
* `POST /` - Sign-up route

## `/stories`
* `GET /` - Returns all stories
* `POST /` - Posts a new story
* `PUT /:storyId` - Edits a story
* `DELETE /:storyId` - Deletes a story

## `/comments/:storyId`
* `GET /` - Returns all comments for a story
* `POST /` - Posts a comment on a story
* `PUT /:commentId` - Edits a comment
* `DELETE /:commentId` - Deletes a comment