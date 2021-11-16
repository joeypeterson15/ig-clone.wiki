
# API Routes
This application uses these API routes to dynamically update the page to create a seemingly single page app for features.

## Posts
A logged in user can create, edit, and delete a post without causing a redirect/refresh
* GET /api/posts/:userId
* POST /api/posts/:userId
* DELETE /api/posts/:postId
* PATCH/PUT /api/posts/:postId

## Comments
A logged in user can create, edit, and delete a comment without causing a redirect/refresh
* POST /api/comments/:postId
* DELETE /app/:listId/:commentId
* PATCH/PUT /app/:listId/:commentId

## Follow
A logged in user can create and delete a follow
* POST/GET /api/follow/
* DELETE /api/follow/:userId
* PATCH/PUT /api/follow/:userId