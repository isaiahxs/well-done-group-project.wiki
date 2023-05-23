# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Account creation feature (sign up, log in, demo log in, sign out)

### Endpoints needed:

#### Get the Current User

- Method: GET
- URL: `/api/session`
- Body: Returns 
```json
{
  "session": { 
    "user": { 
      "id": "int", 
      "username": "string", 
      "profileImage": "string"
    }
  }
}
```

#### Log In a User

- Method: POST
- URL: `/api/session`
- Body: 
Sends 
```
{ username: string, password: string } 
```
Returns 
```
{ session: { user: { id: int, username: string, profileImage: string}}}
```


#### Sign Up a User

- Method: POST
- URL: `/api/users`
- Body: Sends 
```
{ first_name: string, last_name: string, username: string, email: string, password: string } Returns { session: { user: { id: int, username: string, profileImage: string}}}
```


## Stories (CRUD features, and viewing feed)

### Endpoints needed:

#### Get all Stories

- Method: GET
- URL: `/api/stories`
- Body: Returns 
`
{ stories: { storyId : { id : int, authorId: int, title : string, content: string, storyImage : string }}, tags: { tagId : { id : int, name : string }}}
`

#### Get all Stories owned by the Current User

- Method: GET
- URL: `/api/stories/current`
- Body: Returns { stories: { storyId : { id : int, authorId: int, title : string, content: string, storyImage : string }}, tags: { tagId : { id : int, name : string }}} for the current user's stories

## Commenting on Stories

### Endpoints needed:

#### Get all Comments of the Current User

- Method: GET
- URL: `/api/reviews/current`
- Body:  Returns { comments: { commentId : { id : int, authorId: int, content: string, createdAt: datetime }}} for the current user's comments

#### Get all Comments by a Story's ID

- Method: GET
- URL: `/api/story/:storyId`
- IMPORTANT TO NOTE: that URL doesn't change since the comments are a modal that come from the right side of the page
- Body: Returns { comments: { commentId : { id : int, authorId: int, content: string, createdAt: datetime }}} for the comments of the story with :storyId

#### Create a comment for a Story based on the Story's ID

- Method: POST
- URL: `/api/story/:storyId/comments`
- Body: Sends { content: string } Returns { comments: { commentId : { id : int, authorId: int, content: string, createdAt: datetime }}} for the new comment

#### Edit a comment

- Method: PUT
- URL: `/api/comments/:commentId`
- Body: Sends { content: string } Returns { comments: { commentId : { id : int, authorId: int, content: string, createdAt: datetime }}} for the updated comment

#### Delete a comment

- Method: DELETE
- URL: `/api/comment/:commentId`
- Body: Returns { comments: null } and removes the comment with :commentId from the database

## Clapping Stories

### Endpoints needed:

#### Post a clap

- Method: POST
- URL: `/api/stories/:storyId/claps`
- Body: Sends { } Returns { claps: { clapId : { id : int, userId: int, storyId: int }}} for the new clap

#### Delete a clap

- Method: DELETE
- URL: `/api/stories/:storyId/claps/:clapId`
- Body: Sends { userId: int } Returns { claps: null } and removes the clap from the story with :storyId by the user with userId

## Follows and Feed

### Endpoints needed:

#### Follow another user

- Method: POST
- URL: `/api/users/:userId/follow`
- Body: Sends { } Returns { followers: { followerId : { id: int, followerId: int, followingId: int }}} for the new follower

#### Unfollow another user

- Method: DELETE
- URL: `/api/users/:userId/follow`
- Body: Sends { userId: int } Returns { followers: null } and removes the follower from the user with userId

#### Get feed

- Method: GET
- URL: `/api/feed`
- Body: none





