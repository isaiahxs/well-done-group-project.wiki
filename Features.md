# Account creation feature (sign up, log in, demo log in, sign out)

### Models needed:
- Users

### Endpoints needed:

**Get the Current User**

- Method: GET
- URL: /api/session
- Body: none

**Log In a User**

- Method: POST
- URL: /api/session
- Body: [Provide the necessary parameters here]

**Sign Up a User**

- Method: POST
- URL: /api/users
- Body: [Provide the necessary parameters here]

### Components needed:

**UserProfilePage:**

- Renders the page that displays a user's profile information, including their stories, follower count, and user-specific settings

### Wireframes or sketches (Temporary WIPs):

[Include any wireframes or sketches relevant to the account creation feature]

# Clapping Stories

### Models needed:
- Users
- Stories
- Claps (likes)
- Comments

### Endpoints needed:

**Post a clap**
- Method: POST
- URL: /api/stories/:storyId/claps
- Body: [Provide the necessary parameters here]

**Delete a clap**
- Method: DELETE
- URL: /api/stories/:storyId/claps/:clapId
- Body: none

### Components needed:

**ClapButton:**
- A component that allows the user to clap or unclap a story. This component would display the current number of claps and provide interactivity to add or remove a clap.

**StoryDetailPage:**
- Renders the page that shows the details of a specific story, including the story content, comments, claps, and related stories.

### Wireframes or sketches:

[Include any wireframes or sketches relevant to the Clapping Stories feature]

# Commenting on Stories

### Models needed:
- Stories
- Comments
- Claps (users can clap a comment)

### Endpoints needed:

**Get all Comments of the Current User**
- Method: GET
- URL: /api/reviews/current
- Body: none

**Get all Comments by a Story's ID**
- Method: GET
- URL: /api/story/:storyId
- IMPORTANT TO NOTE: that URL doesn't change since the comments are a modal that come from the right side of the page
- Body: none

**Create a comment for a Story based on the Story's id**
- Method: POST
- URL: /api/story/:storyId/comments
- Body: [Provide the necessary parameters here]

**Edit a comment**
- Method: PUT
- URL: /api/comments/:commentId
- Body: [Provide the necessary parameters here]

**Delete a comment**
- Method: DELETE
- URL: /api/comment/:commentId
- Body: none

### Components needed:

**StoryDetailPage:**
- Renders the page that shows the details of a specific story, including the story content, comments, claps, and related stories.

**[Maybe a CommentsPage]**

### Wireframes or sketches:
[Include any wireframes or sketches relevant to the Commenting on Stories feature]

# Commenting on Stories

### Models needed:
- Stories
- Comments
- Claps (users can clap a comment)

### Endpoints needed:

**Get all Comments of the Current User**
- Method: GET
- URL: /api/reviews/current
- Body: none

**Get all Comments by a Story's ID**
- Method: GET
- URL: /api/story/:storyId
- IMPORTANT TO NOTE: that URL doesn't change since the comments are a modal that come from the right side of the page
- Body: none

**Create a comment for a Story based on the Story's id**
- Method: POST
- URL: /api/story/:storyId/comments
- Body: [Provide the necessary parameters here]

**Edit a comment**
- Method: PUT
- URL: /api/comments/:commentId
- Body: [Provide the necessary parameters here]

**Delete a comment**
- Method: DELETE
- URL: /api/comment/:commentId
- Body: none

### Components needed:

**StoryDetailPage:**
- Renders the page that shows the details of a specific story, including the story content, comments, claps, and related stories.

**[Maybe a CommentsPage]**

### Wireframes or sketches:
[Include any wireframes or sketches relevant to the Commenting on Stories feature]

# Stories (CRUD features, and viewing feed)

### Models needed:
- Stories
- Comments (we will just need the quantity)
- Claps (we will just need the quantity)

### Endpoints needed:

**Get all Stories**
- Method: GET
- URL: /api/spots
- Body: none

**Get all Stories owned by the Current User**
- Method: GET
- URL: /api/spots/current
- Body: none

### Components needed:

**HomePage:**
- Renders the homepage of the clone, displaying featured stories, navigation, search bar, etc.

**StoryDetailPage:**
- Renders the page that shows the details of a specific story, including the story content, comments, claps, and related stories.

**CreateStoryPage:**
- Renders the page where users can create, edit, or delete a story, including input fields for the title, content, and tags.

### Wireframes or sketches:
[Include any wireframes or sketches relevant to the Stories feature]