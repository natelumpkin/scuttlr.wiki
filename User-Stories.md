# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent posts.
      * So that I can easily log out to keep my information secure.

## Posts

### Create Posts

* As a logged in user, I want to be able to post new posts.
  * On the '/feed', '/home', or '/user/:userId' page, a create bar is displayed underneath the navbar
  * The create bar includes buttons for Text, Quote, Image, or Video
  * Clicking a button brings me to '/new/:contentType' in a modal form to create a new Post
  * When I'm on the `/new/:contentType` page:
    * A different form is displayed depending on the content type
    * I can write and submit a new post
      * So that I can share my thoughts and memes with my friends.
  * A pen button is displayed on the navbar at all times
  * Clicking the button brings me to '/new' in a modal form to select the content type of the new Post
    * When I'm on the `/new/:contentType` page:
      * A different form is displayed depending on the content type
      * I can write and submit a new post
      * So that I can share my thoughts and memes with my friends.

### Viewing Posts

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent posts.
  * When I'm logged in and on the `/feed` page:
    * Have access to a tab on the `/feed` page that leads to /home and lets me view posts from all users.
    * I can view the posts feed of the most recent posts of users I follow.
      * So that I can read and interact with the thoughts and memes of my friends.
  * When I'm logged out and on the `/home` page:
    * I can view the posts feed of the most recent posts of all users.
      * So that I can read and interact with the thoughts and memes of users new to me.

* As a logged in or logged out user, I want to be able to see all of the posts of a user
  * When I'm on the '/feed' or '/home' page, I can click on an individual post to be brought to '/user/:userId"
  * When I'm on any page, I can click the profile button to reveal a button, that I can click to bring me to my own '/user/:userId' page
  * When I'm on the '/user/:userId' page,
    * Am able to view the posts feed of all of a users' posts, displayed in chronological order
      * So that I can read and interact with another user's posts, or all of my own

* As a logged in _or_ logged out user, I want to be able to view a specific Post and its associated Comments and Likes.
  * When I'm on the `/posts/:id` page:
    * I can view the content of the post, as well as the associated Comments and Likes.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

### Updating Posts

* As a logged in user, I want to be able to edit my Posts by clicking an Edit button associated with the Post anywhere that Post appears.
  * When I'm on the `/feed`, `/home`, or `/users/:id/posts` pages:
    * I can click "Edit" to make permanent changes to any Posts I have posted.
      * So that I can fix any errors I make in my Posts.

### Deleting Posts

* As a logged in user, I want to be able to delete my Posts by clicking a Delete button associated with the Post anywhere that Post appears.
  * When I'm on the `/feed`, `/home`, or `/users/:id/posts` pages:
    * I can click "Delete" to permanently delete a Post I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Comments

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view a specific Post and its associated Comments and Likes.
  * When I'm on an individual post's card on the /feed or /home page:
    * I can view total notes at the bottom of each post, which is the sum of all a post's likes and comments
    * I can click the notes button or reply button to reveal the comments interface
    * I can view the associated comments in this interface
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

### Creating Comments

* As a logged in user, I want to be able to add comments to a specific post
  * When I'm on an individual post's card (either my own or others') on the /feed or /home page:
    * I can click the notes button or reply button to reveal the comments interface
    * A reply form is embedded at the bottom of the comments interface, which can be used to add comments
    * Any added comment is immediately displayed in the comments interface under previous comments
        * So that I can interact with the thoughts and memes of my friends, and add my own thoughts and memes in the comments.

### Updating Comments

* As a logged in user, I want to be able to edit my comments on a specific post
  * When I'm on an individual post's card (either my own or others') on the /feed or /home page:
    * I can click the notes button or reply button to reveal the comments interface
    * A triple-dot menu button is displayed next to my own comments, which I can click to reveal an options menu, which includes an update button
    * Clicking the update button brings up a small modal which can be used to update, delete, or cancel the edit
       * So that when I realize I shouldn't have publicly said something, I can easily change it.
 
### Deleting Comments

* As a logged in user, I want to be able to delete my comments on a specific post
  * When I'm on an individual post's card (either my own or others') on the /feed or /home page:
    * I can click the notes button or reply button to reveal the comments interface
    * A triple-dot menu button is displayed next to my own comments, which I can click to reveal an options menu, which includes a delete button
    * Clicking the delete button brings up a small modal which can be to confirm deletion of the comment
       * So that when I realize I shouldn't have publicly said something, I can easily change remove it.

## Likes

### Viewing Likes

* As a logged in or logged out user, I want to be able to see all the likes a post has received
  * When I'm viewing any post on '/feed', '/home', or '/user/:userId':
    * All of a post's combined comments and likes are summed and displayed at the bottom of each post, next to a notes button
    * I can click the notes button to reveal the notes interface, which includes a likes button, which shows the total number of likes a post has received
    * Clicking the likes button reveals a list of all users who has liked the post
      * So that I can interact with other users who like this post
* As a logged in user, I want to be able to see if I have liked a post
  * When I'm viewing any post on '/feed', '/home', or '/user/:userId':
    * A heart button is displayed at the bottom of each post
    * If I have liked the post, the heart is filled red
    * If I have not liked the post, the heart is transparent
      * So that I can clearly understand if I have liked a post

### Adding Likes

* As a logged in user, I want to be able to like a post
  * When I'm viewing any post on '/feed', '/home', or '/user/:userId':
    * A heart button is displayed at the bottom of each post
    * If I have not liked the post, the heart is transparent
    * Clicking the heart adds my like to that post
      * So that I can show appreciation for posts that I enjoy

### Deleting Likes

* As a logged in user, I want to remove a like a post
  * When I'm viewing any post on '/feed', '/home', or '/user/:userId':
    * A heart button is displayed at the bottom of each post
    * If I have liked the post, the heart is filled red
    * Clicking the heart removes my like to that post
      * So that I can change my mind on posts I accidentally liked or no longer enjoy

## Follows

### Viewing Follows

* As a logged in user, I want to be able to see all the other users I have followed
  * When I'm on any page:
     * I can click my profile button in the navigation bar to reveal a dropdown menu
     * The dropdown menu includes a button to display follows, as well as the number of users I am following
       * Clicking this button brings me to '/following', which displays a list of all the users I am following
     * The dropdown menu also includes a button to display followers, as well as the number of users following me
       * Clicking this button brings me to '/followers', which displays a list of all the users following me
         * So that I can clearly understand who I am following, and who is following me
* As a logged in user, I want to know if I am following the user of any displayed post
  * When I'm viewing a post:
    * A button appears at the top of each post that says 'Follow' if I am not following the user
    * A button appears at the top of each post that says 'Unfollow' if I am following the user
      * So that I can clearly understand who I am following, and who is following me

### Adding Follows

* As a logged in user, I want to be able to follow other users
  * When I'm viewing any post made by a user I am not following, either on '/feed' '/home' or '/users/:userId':
    * A button appears at the top of each post that says 'Follow'
    * Clicking the button adds the user to my Following list
      * So that I can continue to see the posts of users I want to interact with in the future
    * The button changes to 'Unfollow' after I follow them
  * When I'm viewing my Followers list on '/followers':
    * A button appears next to the name of each user who follows me that says 'Follow'
    * Clicking the button adds the user to my Following list
      * So that I can continue to see the posts of users I want to interact with in the future
      
### Deleting Follows

* As a logged in user, I want to be able to unfollow other users
  * When I'm viewing any post made by a user I am following, either on '/feed' '/home' or '/users/:userId':
    * A button appears at the top of each post that says 'Unfollow'
    * Clicking the button removes the user from my Following list
      * So that I can change my mind about seeing the posts of users I want to interact with in the future
  * When I'm viewing my Following list on '/following':
    * A button appears next to the name of each user I follow that says 'Unfollow'
    * Clicking the button removes the user from my Following list
      * So that I can change my mind about seeing the posts of users I want to interact with in the future