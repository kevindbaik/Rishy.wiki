# [User Stories](https://github.com/kevindbaik/Rishy/wiki/User-Stories#user-stories)
## [Users](https://github.com/kevindbaik/Rishy/wiki/User-Stories#users)
## [Sign Up](https://github.com/kevindbaik/Rishy/wiki/User-Stories#sign-up)

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
     - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
     - I would like to also upload a profile image along with a short description about myself.
     - I will also be asked some of my interests (tags), so that my home feed can be accustomed to my preferences. 
     - I would like the website to log me in upon successful completion of the sign-up form.
       - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
     - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

## [Log in](https://github.com/kevindbaik/Rishy/wiki/User-Stories#log-in)
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   - When I'm on the /login page:
      - I would like to be able to enter my email and password on a clearly laid out form.
      - I would like the website to log me in upon successful completion of the lob-up form.
         - So that I can seamlessly access the site's functionality
   - When I enter invalid data on the log-up form:
      - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
         - So that I can try again without needing to refill forms I entered valid data into.

## [Demo User](https://github.com/kevindbaik/Rishy/wiki/User-Stories#demo-user)
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the 
  site as a guest without signing up or logging in.
    - When I'm on either the /signup or /login pages:
      - I can click on a Demo User button to log me in and allow me access as a normal user.
         - So that I can test the site's features and functionality without needing to stop and enter credentials.

## [Log Out](https://github.com/kevindbaik/Rishy/wiki/User-Stories#log-out)
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
     - I can log out of my account and be redirected to a page displaying recent Posts.
        - So that I can easily log out to keep my information secure.

## [1. Posts](https://github.com/kevindbaik/Rishy/wiki/User-Stories#1-posts)
## [Create Posts](https://github.com/kevindbaik/Rishy/wiki/User-Stories#create-posts)
* As a logged in user, I want to be able to create new posts.
   - When I'm on the /new-post page:
      - I can upload and submit a song and an image for a post.
         - So that I can share what I'm currently listening to with friends.
      - I can also add a caption to the post.

## [Viewing Posts](https://github.com/kevindbaik/Rishy/wiki/User-Stories#viewing-posts)
* As a logged in or logged out user, I want to be able to view a selection of the most recent Posts.
   - When I'm on the /posts page:
      - I can view all of the created Posts based on my preferences, or what category (tags) I searched for.
         - So that I can see and interact with what my friends or others are listening to and want to show me.
* As a logged in or logged out user, I want to be able to view a specific post and its details such as the artist name, song, as well as it's associated tags.
    - When I'm on the /posts/:id page:
        - I can view the content of the Post, including the song title and artist, along with similar or "recommended" posts who share the same tags.

## [Updating Posts](https://github.com/kevindbaik/Rishy/wiki/User-Stories#updating-posts)
*As a logged in user, I want to be able to edit my Posts by clicking an Edit button associated with the Post anywhere that Post appears.
   - When I'm on the /posts, /posts/:id, or /users/:id/posts pages:
      - I can click "Edit" to make permanent changes to Posts I have created.
         - So that I can fix any errors I make in my posts.

## [Deleting Posts](https://github.com/kevindbaik/Rishy/wiki/User-Stories#deleting-posts)
*As a logged in user, I want to be able to delete my Posts by clicking a Delete Button associated with the Post anywhere that Post appears.
  - When I'm on the /posts, /posts/:id, or /users/:id/posts pages:
     - I can click "Delete" to permanently delete a Post I have created.
        - So that I can easily remove any songs or pictures I no longer want others to see.

## [2. Comments](https://github.com/kevindbaik/Rishy/wiki/User-Stories#2-comments)
## [Create Comments](https://github.com/kevindbaik/Rishy/wiki/User-Stories#create-tags)
*As a logged in user, I want to be able to post new comments.
   - When I'm on the /posts/:postId page:
      - I should be able to click on the "create comment" button for any of post I didn't create.
      - I can type in any text I want and leave my feedback.
         - So that I can share my opinion and discuss with others.

## [Viewing Comments](https://github.com/kevindbaik/Rishy/wiki/User-Stories#viewing-comments)
*As a logged in or logged out user, I want to be able to view all comments of a post.
   - When I'm on the /posts page:
      - I should be able to see all comments on a post ordered from most recent to oldest.
     

## [Updating Comments](https://github.com/kevindbaik/Rishy/wiki/User-Stories#updating-comments)
*As a logged in user, I want to be able to edit my comment of a post by clicking on an "Edit" button.
   - When I'm on the /posts/:id:
      - I can click "Edit" to make permanent changes to my comment on a post.
         - So that I can fix any errors I make in my comment.

## [Deleting Comments](https://github.com/kevindbaik/Rishy/wiki/User-Stories#deleting-comments)
*As a logged in user, I want to be able to delete my comments by clicking a "Delete" button on a post.
   - When I'm on the /posts/:id:
      - I can click "Delete" to permanently delete my comment I have associated with the post and will also no longer appear all comments. 
          - So that when I realize that I made a mistake or a typo, I can remove it completely. 