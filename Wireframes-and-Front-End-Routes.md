# Wireframes and Front End Routes

## Wireframes 

### Splash Page:
![Splash Page](assets/splash_PostIt.JPG)

### Home Page
* Home Page goes here

### Friends Page
* Friends Page goes here

### MyPosts Page
* Myposts page goes here

### Answer Page
* Answer page goes here

### Personal Page [Bonus]
* Personal Page goes here

## Front End Routes

### Splash Page
`GET /`
* Log In/Sign Up page

### Home Page
`GET /user/:id`
* Home page queries all the posts friends have made to you

### Friends Page
`GET /friends`
* Friends page queries all the friends you have

### MyPosts Page
`GET /posts`
* MyPosts page queries all the posts you have made 

### Answers Page
`GET /answers`
* Queries all the answers made to a user
* [Possible refactor to make an individual posts page, with their answers]

### Personal Page [Bonus]
`Get /user/:id/personal`

