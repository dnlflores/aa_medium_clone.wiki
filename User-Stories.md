# User Stories
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/users/register` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality
 * When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
     password).
       * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/users/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the log-in form.
        * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
        password).
         * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to 
  visit the site as a guest without signing up or logging in.
   * When I'm on either the `/users/register` or `/users/login` pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent shorts.
        * So that I can easily log out to keep my information secure.

# Shorts
## Creating Shorts
* As a logged in user I want to be able to post new Shorts.
  * When I am on the `/shorts/post` page:
    * I can write and post a new short
      * So I can tell my friends a cool short story
    * I can choose a category/topic that my short is apart of
      * So I can tell people stories with similar interests
## Viewing Shorts
* As a logged in or logged out user, I want to be able to view a selection of recent shorts
  * When I'm on the `/shorts` page: 
    * I can view 15 most recently posted shorts
      * So I can read and interact with the thoughts and viewpoints of other readers that have similar interests
* As a logged in or logged out user, I want to be able to view a specific shorts and its associated comments and likes. 
  * When I'm on the `/shorts/:id` page:
    * I can view the content of the short as well as associated comments and likes.
      * So I can see other readers thoughts and opinions and be able to share my own thoughts and opinions on shorts
## Updating Shorts
* As a logged in user, I want to be able to edit my previously posted shorts.
  * When I'm on the `/shorts/:id` or `/users/:id` page: 
    * I can update the content of the short
       * So I can clarify or edit spelling mistakes
## Deleting Shorts
* As a logged in user, I want to be able to edit my previously posted shorts.
  * When I'm on the `/shorts/:id` or `/users/:id` page: 
    * I can click delete to permanently remove a short
       * So if I am not proud of short I can remove it
# Comments
## Creating Comments
* As a logged in user I want to be able to post new comments.
  * When I am on the `/comments/post` page:
    * I can write and post a new comment
      * So I can tell fellow readers my opinion on the short
## Viewing Comments
* As a logged in or logged out user, I want to be able to view a selection of recent comments
  * When I'm on the `/shorts/:id/comments` page: 
    * I can view 5 most recently posted comments
      * So I can read and interact with the thoughts and viewpoints of other readers that have similar/different opinions
## Updating Comments
* As a logged in user, I want to be able to edit my previously posted comments.
  * When I'm on the `/comments/:id` or `/users/:id` page: 
    * I can update the content of the comments
       * So I can clarify or edit spelling mistakes
## Deleting Comments
* As a logged in user, I want to be able to edit my previously posted comments.
  * When I'm on the `/comments/:id` or `/users/:id` page: 
    * I can click delete to permanently remove a comment
       * So if I am not proud of comment I can remove it
# Likes
## Creating Likes
* As a logged in user, I want to be able to like shorts
  * When I'm on the `/shorts/:id` page: 
    * I can like shorts
      * So I can let others know that I am interested in the short
## Viewing Likes
* As a logged in or logged out user, I want to be able to view the amount of likes on a short
  * When I'm on the `/shorts/:id` or `/shorts` page: 
    * I can view the numeric integer amount of likes that are on a specific short
      * So I can determine if I want to read the short
* As a logged in user, I want to see who is liking shorts
  * When I'm on the `/shorts/:id` or `/shorts` page: 
    * I can see who exactly liked that short
      * So it is clearer to me if the likes are relevant to people who have similar interests as me
## Deleting Likes
* As a logged in user, I want to be able to remove likes I have made on a short
  * When I'm on the `/shorts/:id` or `/shorts` page: 
    * I can remove a like if I already had one on the short
      * So if I change my mind about a short I can remove the like
# Follows and Feed
## Creating a follow
* As a logged in user, I want to be able to follow other users
  * When I'm on the `users/:id` page:
    * I can follow the specific user
      * So I can see related shorts that user has interests in or has created
## Viewing follows
* As a logged in user, I want to be able to see who I am following and who others are following
  * When I'm on the `users/:id` page: 
    * I can view the users following that user
      * So that I may also follow those users if they have similar interests
    * I can view my followers
      * So I can see who is supporting me and how popular my page is
## Viewing Feeds
* As a logged in user, I want to be able to see shorts based off of the users that I am following
  * When I am on the `/home` page: 
    * I can view 15 of the most relevant posts to me
      * So I can quickly start reading new shorts that are of interest to me
## Deleting Follows 
* As a logged in user, I want to be able to not follow a user that I had previously followed
  * When I'm on the `users/:id` page: 
    * I can unfollow the specific user
      * So I will no longer see that users shorts if I am no longer interested in that user
