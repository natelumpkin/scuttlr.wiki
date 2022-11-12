## DATABASE SCHEMA
![](https://i.imgur.com/Ahag828.png)

## USER AUTHENTICATION/AUTHORIZATION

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

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /users/:userId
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
  * URL: /users/login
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
  * URL: /users/signup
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

## POSTS

### Get all Posts

Returns all the posts.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /posts
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "postType": "text",
          "title": "Superbowl Ads",
          "text": "They get worse every year.",
          "notes": 12 (aggregate data query),
          "Media": [
            {
               "id": 1,
               "mediaType": "video",
               "mediaUrl": "https://open.appacademy.io/learn/flask-with-react"
            }
          ],
          "User": {
             "id": 1,
             "username": "demo-user",
             "profileImageUrl": "pokemon.jpg",
             "following": True (aggregate query?)
          }
        }
      ]
    }
    ```

### Get all Posts of Followed Users

Returns all the posts by followed users.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /posts/following
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "postType": "text",
          "title": "Superbowl Ads",
          "text": "They get worse every year.",
          "notes": 12 (aggregate data query),
          "Media": [
            {
               "id": 1,
               "mediaType": "video",
               "mediaUrl": "https://open.appacademy.io/learn/flask-with-react"
            }
          ],
          "User": {
             "id": 1,
             "username": "demo-user",
             "profileImageUrl": "pokemon.jpg",
             "following": True (aggregate query?)
          }
        }
      ]
    }
    ```

### Get all Posts of a User

Returns all the posts owned (created) by a particular user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /users/:userId/posts
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "postType": "text",
          "title": "Superbowl Ads",
          "text": "They get worse every year.",
          "notes": 12 (aggregate data query),
          "Media": [
            {
               "id": 1,
               "mediaType": "video",
               "mediaUrl": "https://open.appacademy.io/learn/flask-with-react"
            }
          ],
          "User": {
             "id": 1,
             "username": "demo-user",
             "profileImageUrl": "pokemon.jpg",
          }
        }
      ]
    }
    ```

### Create a Post

Creates and returns a new spot.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /posts
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "userId": 1,
      "postType": "video",
      "title": "How to Use Flask With React",
      "text": "In 24 short weeks"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	  "id": 1,
      "userId": 1,
      "postType": "video",
      "title": "How to Use Flask With React",
      "text": "In 24 short weeks",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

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
        "postType": "Post type is required"
      }
    }
    ```

### Add Media to a Post based on the Post's id

Create and return a new media entry for a post specified by id.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request
  * Method: POST
  * URL: /posts/:postId/media
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "postId": 1,
      "contentType": "video",
      "mediaUrl": "https://open.appacademy.io/learn/flask-with-react"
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
      "postId": 1,
      "contentType": "video",
      "mediaUrl": "https://open.appacademy.io/learn/flask-with-react",
      "createdAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

### Edit a Post

Updates and returns an existing post.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request
  * Method: PUT
  * URL: /posts/:postId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "userId": 1,
      "title": "How to Use Flask Without React",
      "text": "In 24 short weeks"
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
      "title": "How to Use Flask Without React",
      "text": "In 24 short weeks",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:40:36"
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Post

Deletes an existing post.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request
  * Method: DELETE
  * URL: /posts/:postId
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

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## COMMENTS

### Get all Comments by a Post's id

Returns all the reviews that belong to a post specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /posts/:postId/comments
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
          "postId": 1,
          "comment": "This was an awesome post!",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "username": "Jsmith",
            "profileImageUrl": "pokemon.jpg"
          }
        }
      ],
      "totalComments": 12
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Comment for a Post based on the Post's id

Create and return a new review for a post specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /posts/:postId/comments
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "This was an awesome post!"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "postId": 1,
      "comment": "This was an awesome post!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "comment": "Comment text is required"
      }
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

### Edit a Comment

Update and return an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  * Method: PUT
  * URL: /comments/:commentId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "This was a terrible post!",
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
      "postId": 1,
      "comment": "This was a terrible post!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "review": "Comment text is required"
      }
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Comment

Delete an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user _or_ the post owner
* Request
  * Method: DELETE
  * URL: /comments/:commentId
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

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
      "statusCode": 404
    }
    ```

## LIKES

### Get all Likes for a Post based on the Post's id

Return all the likes for a spot specified by id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /posts/:postId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "likes": [
        {
	      "id": 1,
	      "userId": 1,
          "postId": 1,
          "User": {
             "id": 1,
             "username": 1,
             "profileImageUrl": "pokemon.jpg",
             "following": True
          }
        }
      ],
      "totalLikes": 12
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

### Like a Post based on the Post's id

Create and return a new like on a post specified by id.

* Require Authentication: true
* Require proper authorization: User must be logged in
* Request
  * Method: POST
  * URL: /posts/:postId/likes
  * Body:

    ```json
    {
      "postId": 1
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
      "postId": 1,
      "createdAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Like

Delete an existing like.

* Require Authentication: true
* Require proper authorization: Must have already liked the post
* Request
  * Method: DELETE
  * URL: /post/:postId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Like successfully removed from post <postId>",
      "statusCode": 200
    }
    ```

* Error response: User has not liked this post
  * Status code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
  ```json
    {
      "message": "User does not have a like for this post",
      "statusCode": 404
    }
    ```

* Error response: Couldn't find a post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```

## FOLLOWING

### Get all Followers for a User based on the User's id

Return all the followers for a user specified by id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /users/:userId/followers
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Followers": [
        {
	      "id": 1,
	      "followerId": 1,
          "User": {
             "id": 1,
             "username": 1,
             "profileImageUrl": "pokemon.jpg",
             "following": False
          }
        }
      ],
      "totalFollowers": 12
    }
    ```

* Error response: Couldn't find a User with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```

### Get all Users Followed by the Current User

Return all the followers for a user specified by id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /users/:userId/following
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Following": [
        {
	      "id": 1,
	      "userId": 1,
          "User": {
             "id": 1,
             "username": 1,
             "profileImageUrl": "pokemon.jpg",
             "following": True
          }
        }
      ],
      "totalFollowing": 12
    }
    ```

* Error response: Couldn't find a User with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Follow

Follow another user

* Require authentication
* Require proper authorization: User must be logged in
* Request
  * Method: POST
  * URL: /users/:userId/follows
  * Body: None

* Successful Response
 * Status code: 201
 * Headers:
  * Content-Type: application/json
 * Body: 
    ```json
    {
      "message": "User <currentId> successfully following user <userId>",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a user with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User <userId> couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Already following the current user
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User <currentUserId> is already following User <userId>",
      "statusCode": 403
    }
    ```

### Delete a Follow

Delete an existing follow.

* Require Authentication: true
* Require proper authorization: Must be logged in, Only the current user can remove their follows
* Request
  * Method: DELETE
  * URL: /user/:userId/follows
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

* Error response: Current user is not following specified user
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User <currentUserId> is not following user <userId>",
      "statusCode": 404
    }
    ```

## MEDIA

### Create a Media Entry Based on a Post's Id

Create and return a new media entry on a post specified by id.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request
  * Method: POST
  * URL: /posts/:postId/media
  * Body:

    ```json
    {
      "mediaType": "image",
      "mediaUrl": "supercoolthing.jpg"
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
      "postId": 1,
      "mediaType": "image",
      "mediaUrl": "supercoolthing.jpg",
      "createdAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found",
      "statusCode": 404
    }
    ```