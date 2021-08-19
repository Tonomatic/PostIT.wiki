# Database Schema and Backend Routes

## Database Schema 
![image](https://user-images.githubusercontent.com/74742629/130112693-fc1e9dcb-fdde-4a38-895b-dce7299e0898.png)

## Backend Routes

### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

### Friends
`GET /api/friends`
* Returns all the friends from a user
`POST /api/friends`
* Adds a new friend to the user's friends list
`GET /api/friends/:id`
* Returns specific friend
`DELETE /api/friends/:id`
* Deletes specific friend

### Posts 
`GET /api/posts`
* Returns all the posts from a user

`POST /api/posts`
* Creates a post 

`GET /api/posts/:id`
* Returns a specific post

`PUT /api/posts/:id`
* Edits the information on a specific post

`DELETE /api/posts/:id`
* Deletes specific post 

### Answer 
`POST /api/posts/:PostId/answers`
* Creates an answer for a specific post

`DELETE /api/posts/:PostId/answers/:id`
* Deletes an answer from a specific post

`GET /api/posts/:PostId/answers`
* Returns all the answers from a specific post








