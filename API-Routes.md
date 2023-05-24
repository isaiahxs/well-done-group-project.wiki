# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Account creation feature (sign up, log in, demo log in, sign out)

### Endpoints needed:

#### Get the Current User

- Method: GET
- URL: `/api/session`
- Body:  
Response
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
Request 
```json
{
  "username": "string", 
  "password": "string"
}
```
Response 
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


#### Sign Up a User

- Method: POST
- URL: `/api/users`
- Body: 
Request 
```json
{ 
  "first_name": "string", 
  "last_name": "string", 
  "username": "string", 
  "email": "string", 
  "password": "string" 
} 

```
Response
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


## Stories (CRUD features, and viewing feed)

### Endpoints needed:

#### Get all Stories

- Method: GET
- URL: `/api/stories`
- Body: 
Response 
```json
{ 
  "stories": { 
    "storyId" : { 
      "id" : "int", 
      "authorId": "int", 
      "title" : "string", 
      "content": "string", 
      "storyImage" : "string" 
    }
  }, 
  "tags": { 
    "tagId" : { 
      "id" : "int", 
      "name" : "string" 
    }
  }
}

```

Create a new Story

- Method: POST
- URL: /api/stories
- Body:
Request 
```json
{ 
  "authorId": "int", 
  "title": "string", 
  "content": "string", 
  "storyImage": "string" 
}
```

Response
```json
{ 
  "storyId": {
    "id": "int", 
    "authorId": "int", 
    "title": "string", 
    "content": "string", 
    "storyImage": "string"
  }
}
```

#### Update an existing Story

- Method: PUT
- URL: /api/stories/{storyId}
- Body:
Request 
```json
{ 
  "authorId": "int", 
  "title": "string", 
  "content": "string", 
  "storyImage": "string" 
}

```

Response
```json
{ 
  "storyId": {
    "id": "int", 
    "authorId": "int", 
    "title": "string", 
    "content": "string", 
    "storyImage": "string"
  }
}
```


#### Get all Stories owned by the Current User

- Method: GET
- URL: `/api/stories/current`
- Body: 
Response 
```json
{ 
  "stories": { 
    "storyId" : { 
      "id" : "int", 
      "authorId": "int", 
      "title" : "string", 
      "content": "string", 
      "storyImage" : "string" 
    }
  }, 
  "tags": { 
    "tagId" : { 
      "id" : "int", 
      "name" : "string" 
    }
  }
}

```


#### Create a story

- Method: POST
- URL: `/api/stories`
- Body: 
Response 
Redirects to new story
```json
{ 
  "stories": { 
    "storyId" : { 
      "id" : "int", 
      "authorId": "int", 
      "title" : "string", 
      "content": "string", 
      "storyImage" : "string" 
    }
  }, 
  "tags": { 
    "tagId" : { 
      "id" : "int", 
      "name" : "string" 
    }
  }
}

```

## Commenting on Stories

### Endpoints needed:

#### Get all Comments of the Current User

- Method: GET
- URL: `/api/reviews/current`
- Body:  
Response 
```json
{ 
  "comments": { 
    "commentId" : { 
      "id" : "int", 
      "authorId": "int", 
      "content": "string", 
      "createdAt": "datetime", 
      "updatedAt": "datetime" 
    }
  }
}

```
#### Get all Comments by a Story's ID

- Method: GET
- URL: `/api/story/:storyId`
- IMPORTANT TO NOTE: that URL doesn't change since the comments are a modal that come from the right side of the page
- Body: 
Response 
```json
{ 
  "comments": { 
    "commentId" : { 
      "id" : "int", 
      "authorId": "int", 
      "content": "string", 
      "createdAt": "datetime", 
      "updatedAt": "datetime" 
    }
  }
}

```

#### Create a comment for a Story based on the Story's ID

- Method: POST
- URL: `/api/story/:storyId/comments`
- Body: 
Request 
```json
{ 
  "content": "string" 
} 

```

#### Edit a comment

- Method: PUT
- URL: `/api/comments/:commentId`
- Body: 
Request 
```json
{
  "content": "string"
} 

```
Response 
```json
{ 
  "comments": { 
    "commentId" : { 
      "id" : "int", 
      "authorId": "int", 
      "content": "string", 
      "createdAt": "datetime", 
      "updatedAt": "datetime" 
    }
  }
}


```

#### Delete a comment

- Method: DELETE
- URL: `/api/comment/:commentId`
- Body: 
Response 
```json
{

}
```

## Clapping Stories

### Endpoints needed:

#### Post a clap

- Method: POST
- URL: `/api/stories/:storyId/claps`
- Body: 
Request 
```json
{ }
``` 
Response 
```json
{ 
  "claps": { 
    "clapId" : { 
      "id" : "int", 
      "userId": "int", 
      "storyId": "int"
    }
  }
}

```

#### Delete a clap

- Method: DELETE
- URL: `/api/stories/:storyId/claps/:clapId`
- Body: 
Request 
```json
{
  "userId": "int"
} 

```

Response 
```json
{

}

```


## Follows and Feed

### Endpoints needed:

#### Follow another user

- Method: POST
- URL: `/api/users/:userId/follow`
- Body: 
Request 
```json
{ }
``` 
Response 
```json
{ 
  "followerId" : { 
    "id": "int", 
    "followerId": "int", 
    "authorId": "int"
  }
}

```
#### Unfollow another user

- Method: DELETE
- URL: `/api/users/:userId/follow`
- Body: 
Request 
```json
{
  "userId": "int"
} 
``` 
Response 
```json
{

}
```

#### Get feed

- Method: GET
- URL: `/api/feed`
- Body: 
Request
```json
{ 
  "feed": { 
    "storyId" : { 
      "id" : "int", 
      "authorId": "int", 
      "title": "string", 
      "content": "string", 
      "storyImage" : "string",
      "createdAt": "datetime", 
      "updatedAt": "datetime"
    }
  }
}
```





