# Endpoints that require authentication:

* /me (GET) - Retrieve current user basic info
* /stories (POST) - Create a new user story
* /stories/:storyId (PUT) - Update a story
* /stories/:storyId (DELETE) - Delete a story
* /profiles/:userId/follows (POST) - Follow another user
* /profiles/:userId/follows (DELETE) - Unfollow another user
* /stories/:storyId/likes (POST) - Like a story
* /stories/:storyId/likes (DELETE) - Unlike a story
* /comments/:commentId/likes (POST) - Like a comment
* /comments/:commentId/likes (DELETE) - Unlike a comment
* /comments/:commentId (PUT) - Update a comment
* /comments/:commentId (DELETE) - Delete a comment

# Endpoints that require proper authorization:

* /stories (POST) - Create a new user story
* /stories/:storyId (PUT) - Update a story
* /stories/:storyId (DELETE) - Delete a story
* /profiles/:userId/follows (POST) - Follow another user
* /profiles/:userId/follows (DELETE) - Unfollow another user
* /comments/:commentId (PUT) - Update a comment
* /comments/:commentId (DELETE) - Delete a comment

# Endpoints that require a current user to be logged in:

* /me (GET) - Retrieve current user basic info
* /stories (POST) - Create a new user story
* /stories/:storyId (PUT) - Update a story
* /stories/:storyId (DELETE) - Delete a story
* /profiles/:userId/follows (POST) - Follow another user
* /profiles/:userId/follows (DELETE) - Unfollow another user
* /stories/:storyId/likes (POST) - Like a story
* /stories/:storyId/likes (DELETE) - Unlike a story
* /comments/:commentId/likes (POST) - Like a comment
* /comments/:commentId/likes (DELETE) - Unlike a comment
* /comments/:commentId (PUT) - Update a comment
* /comments/:commentId (DELETE) - Delete a comment