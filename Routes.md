## Splash Page - / (if no session user exists)
### Methods:
* GET - /
* POST - /login

***

## NavBar
### Methods:
* POST - /search/:field
* GET - Create Post Modal - /createpost
* GET - Profile Page - /account/:id
* GET - Main Feed Page - /
***

## Main Feed - / (if session user exists)
### Methods:
* GET - /
* POST - /createcomment (the comment box will be a separate component)

***

## Sign-up Page - /signup
### Methods:
* GET - /signup
* POST - /signup

***

## Individual Post Page - /post/:id
### Methods:
* GET - /post/:id
* PUT - /post/:id - Modal
* PUT - /comment/:id - Modal
* DELETE - /post/:id
* DELETE - /comment/:id

***

## Search Result Page - /search/:field
### Methods:
* GET - /search/:field


***

## Follows - /follows/:id
### Methods:
* POST - /follows/:id
* DELETE - /follows/:id