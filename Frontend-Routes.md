## `/`

### Homepage
This page displays:
* A list of stories available for the user to read
* Links to different genre pages
* Links for a user to login and sign-up
  * The login form is a modal

For a logged-in user:
* A link to view their own stories
* A link to publish a story

## `/signup`
This page displays a sign-up form

## `/:genre-name`
This page displays all the hosted stories included in that genre

## `/my-stories`
This page displays all stories that the currently logged-in user has published. It is inaccessible to logged-out users

## `/stories/new`
This page displays a form for a user to publish their own stories. It is inaccessible to logged-out users.

## `/stories/:storyId`
This page displays an individual story
* Comments are displayed form the right when a user hits the comment icon

If a user is logged-in: 
* They are able to leave comments on the story

If a story/comment belongs to the currently logged-in user:
* They are able edit and delete their own story/comments on this page
* All edit and delete functionalities are modals