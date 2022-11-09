# USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

# Users
### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```
# Tracks
### Get the current tracks

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/:artist-:song
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Songs": [
        {
         "id": 1,
         "albumCover": "img.url",
         "songName": "skeletons",
         "artistName": "Keshi",
         "soundTrack": "track.url"
         "releaseDate": "July 16, 2019"
         "lyrics": "",
         "upvote": "10000"
         "createdAt": "2021-11-19 20:39:36",
         "updatedAt": "2021-11-19 20:39:36",
        }
       ]
    }
    ```

### Get all Songs of the Artist

Returns all Songs of the Artist.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/:artist
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Songs": [
        {
          "id": 1,
          "userId": 1,
          "userName": "Kelly"
          "albumCover": "img.url",
          "songName": "skeletons",
          "artistName": "Keshi"
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```
* Error response: Couldn't find an Artist with the specified Artist id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Artist couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Song

Creates and returns a new song

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/:artist-:song
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Songs": [
        {
         "id": 1,
         "albumCover": "img.url",
         "songName": "skeletons",
         "artistName": "Keshi",
         "soundTrack": "track.url"
         "releaseDate": "July 16, 2019"
         "lyrics": "",
         "createdAt": "2021-11-19 20:39:36",
         "updatedAt": "2021-11-19 20:39:36",
        }
       ]
    }
    ````

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "Song title is required",
        "url": "Audio is required"
      }
    }
    ```


* Error response: Couldn't find an artist with the specified Artist Id 
  is not null
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Artist couldn't be found",
      "statusCode": 404
    }
    ```
### Edit a Track

Updates and returns an existing track.

* Require Authentication: true
* Require proper authorization: Track must be created by the current user
* Request
  * Method: PUT
  * URL: /api/:artist-:song/edit
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Songs": [
        {
         "id": 1,
         "albumCover": "img.url",
         "songName": "skeletons",
         "artistName": "Keshi",
         "soundTrack": "track.url"
         "releaseDate": "July 16, 2019"
         "lyrics": "",
        }
       ]
    }
    ````

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Songs": [
        {
         "id": 1,
         "albumCover": "img.url",
         "songName": "skeletons",
         "artistName": "Keshi",
         "soundTrack": "track.url"
         "releaseDate": "July 16, 2019"
         "lyrics": "",
         "upvote": "10000"
         "createdAt": "2021-11-19 20:39:36",
         "updatedAt": "2021-11-19 20:39:36",
        }
       ]
    }
    ````

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "title": "Song title is required",
        "url": "Audio is required"
      }
    }
    ```

* Error response: Couldn't find a track with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Track couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Track

Deletes an existing Track.

* Require Authentication: true
* Require proper authorization: Track must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/:artist-:song
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Track with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Track couldn't be found",
      "statusCode": 404
    }
    ```

# Annotation



## Get an annotation by Id

Return an annotation based on the annotation's Id
* Require Authentication: false
* Request
  * Method: GET
  * URL: /annotation/:id
  * Body: none

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

     ```json
    {
      "Annotations": 
        {
          "id": 1,
          "trackId": 1,
          "userId": 1,
          "annotation": "This is first annotation",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",  
        }      
    }
    ```
    
## Create a new annotation

Create a new annotation on a public web page.
* Require Authentication: True
* Request
  * Method: POST
  * URL: /annotation
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "annotation": "This is new annotation!",      
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Annotations": 
        {
          "id": 1,
          "trackId": 1,
          "userId": 1,
          "annotation": "This is new annotation",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",  
        }      
    }
    ```

* Error response: need to be Login/create account to create annotation
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Need to Login or create account to create annotation",
      "statusCode": 404
    }
    ```

## Edit an annotation

Updates an annotation created by the authenticated user
* Require Authentication: True
* Request
  * Method: PUT
  * URL: /annotations/:id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "annotation": "This is an edit annotation",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Annotations": 
        {
          "id": 1,
          "trackId": 1,
          "userId": 1,
          "annotation": "This is an edit annotation",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",  
        }      
    }
    ```

* Error response: need to be Login/create account to create annotation
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Need to Login or create account to create annotation",
      "statusCode": 404
    }
    ```

## Delete annotation

Delete an existing annotation
* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/reviews/:reviewId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: need to be Login/create account to create annotation
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Need to Login or create account to create annotation",
      "statusCode": 404
    }
    ```
### Upvote
## Upvote to Annotation by it's Id

Upvoting on annotation by it's Id
* Require Authentication: true
* Request
  * Method: PUT
  * URL: /annotations/:id/upvote
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "upvote": "+1",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Upvotes": 
        {
          "id": 1,
          "annotationId": 1,
          "upvote": "+1",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",  
        }      
    }
    ```

* Error response: need to be Login/create account to create annotation
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Need to Login or create account to create annotation",
      "statusCode": 404
    }
    ```

* Error response: Need to be not voted yet but login
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Need to be not vote yet but login" ,
      "statusCode": 404
    }
    ```


    
## Downvote to Annotation by it's Id

Downvoting on annotation by it's Id
* Require Authentication: true
* Request
  * Method: PUT
  * URL: /annotations/:id/upvote
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "upvote": "-1",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

     ```json
    {
      "Upvotes": 
        {
          "id": 1,
          "annotationId": 1,
          "upvote": "+1",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",  
        }      
    }
    ```

* Error response: need to be Login/create account to create annotation
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Need to Login or create account to create annotation",
      "statusCode": 404
    }
    ```

* Error response: Need to be not voted yet but login
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Need to be not vote yet but login" ,
      "statusCode": 404
    }
    ```


## Unvote to Annotation by it's Id
Downvoting on annotation by it's Id
* Require Authentication: true
* Require proper authorization: vote must voted by the current user 
* Request
  * Method: PUT
  * URL: /annotations/:id/upvote
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "upvote": "-1",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

     ```json
    {
      "Upvotes": 
        {
          "id": 1,
          "annotationId": 1,
          "upvote": "+1",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",  
        }      
    }
    ```

* Error response: need to be Login/create account to create annotation
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Need to Login or create account to create annotation",
      "statusCode": 404
    }
    ```

* Error response: Need to be vote 
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Need to be not vote" ,
      "statusCode": 404
    }
    ```

# Comments

## Get all Comments by a Track's id

Returns all the Comments that belong to a Track specified by Track's id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/tracks/:trackId/comments
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Comments": [
        {
          "id": 1,
          "userId": 1,
          "trackId": 1,
          "comment": "We got London on da track!",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "Track": {
            "id": 1,
            "userId": 1,
            "lyrics": "123 Disney Lane",
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
          },
        }
      ]
    }
    ```

* Error response: Couldn't find a Track with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Track couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Comment for a Track based on the Tracks's id

Create and return a new comment for a Track specified by the Track's id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/tracks/:trackId/comments
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "We the best music!",
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
       "id": 1,
       "userId": 1,
       "trackId": 1,
       "comment": "We the best music!",
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
     }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "body": "Comment body text is required"
      }
    }
    ```

### Edit a Comment

Update and return an existing comment.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/tracks/:trackId/comments
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "We NOT the best music!",
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
       "id": 1,
       "userId": 1,
       "trackId": 1,
       "comment": "We NOT the best music!",
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-20 20:39:36",
     }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "body": "Comment body text is required"
      }
    }
    ```

### Delete a Comment

Update and return an existing comment.

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/tracks/:trackId/comments
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
      "message": "Successfully deleted",
      "statusCode": 200
     }
    ```
