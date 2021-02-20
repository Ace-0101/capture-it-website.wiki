## Login 
  As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.
### Questions
  * Will the user enter a username or an email address to login?
    * User will login via email and password
  * What routes should we use for login?
    * User will login via /login route
  * Where should the user be redirected after login?
    * User will be redirected to the / homepage
  * What happens if they successfully login?
    * They get redirected to homepage '/'
  * Will we allow OAuth authentication via a third party?
    * Not yet -- maybe in a future story
  * What happens if the user enters the wrong password?
    * Display the message Invalid Login :( please try again.
  * What happens if they don't want to enter their personal information? 
    * Have guest login/entry 
  * What kind of authentication should we use? 
    * Bcrypt
### Acceptance Criteria 
 1 Given that I am a logged out user
   * When I am on the / route
       * Then logged out user will see product examples and if clicked anywhere they should see the login form
   * When I enter the wrong email  
       * Then I get an error message 'Invalid credential'
   * When I enter the wrong password
       * Then I get an error message 'Invalid credential'
   * When I enter the right password and email
       * Then I am redirected to /home
 2 Given that I am a logged-in user
       * When I refresh any page I will stay logged in

## Signup
  As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access CaptureIt
### Questions
  * Will the user enter an email to sign up or a username?
    * The user will enter an email
  * Will we confirm their password?
    * No
  * Should we include other fields to signup?
    *Yes, Email, Password, and Age.
  * Should the emails be unique?
    * Yes
  * Should the password need to include symbols and numbers? 
    * No
  * Where should we redirect a signed-up user?
    * The user will be redirected to /home
### Acceptance 
  1. Given that I am a user who has not signed up yet
    * When I am on the / route
      * Then there will be examples of the products displayed 
    * When I click anywhere
      * Then a form will pop up with a field for email, password, and age
    * When I fill out the email form with an email that already exists
      * Then I am alerted that the account already exists and encouraged to sign in
    * When I fill out the form and the passwords do not match
      * Then I am prompted to match the passwords

## Search
  As a user, I want to be able to search for products so that I can find tech that relates to my interests and needs.
### Questions
  * Will the user be able to search for other users?
    * Not users but photos as product
  * Will the user be redirected when they search?
    * NO! The page will live load results after they hit enter.
  * Will the search return products that match the search exactly, or will products with the search term as a substring also be returned?
    * Products with the query as a substring will also be returned
  * What happens if there are no results for their search?
    * The user will be presented with a message saying ':( No results found'
  * Where will the search bar be?
    * The search bar will be on the nav bar at the top
### Acceptance Criteria
  * Given that I am a user on the products page
    * When I want to find a specific product
      * Then there will be a nav bar at the top with a search bar
    * When I enter text into the search bar
      * Then products that contain that text anywhere in their name will be live loaded onto the page, replacing the usual list of 
       products that are listed

    * When my search for a phrase/word that no product contains
      * Then I will see no products, only the message ':( No results found'
# Products Page
  As a user, I want to be able to read information about the posts and leave comments on the post. 
## Questions
  * If a user leaves a comment, are they able to edit the comment?
    * Users will be able to edit their comments. 
  * If a user leaves a comment, are they able to delete the comment?
    * Users will be able to delete their comments. 
  * Bonus: Will the users be able to reply to other comments?
    * Users will be able to respond to other comments and it will appear underneath and indented to parent comment. 
  * If you click on a username, what happens? 
    * You will be redirected to the User Profile page. 
  * Will the Post creator be able to edit the post?
    * Post creators will be able to edit their posts. 
## Acceptance Criteria
  * Given that a user is not logged into an account
    * they have to otherwise samples will be displayed.
  * Given that a user is logged into an account
    * They will be able to comment on the post.
  * When a user creates a comment on a post
    * They will be able to edit and delete their comment.
  * When a user clicks on a username
    * They will be redirected to that user’s profile page.
  * When a post creator creates the post
    * They will be able to edit and delete the post.




# Profile 
  * As a user I want to be able to view my profile and access it, also I want to be able to edit 
## Questions
  * will they have a profile picture of them
     * yes
  * will we show the name of the user 
    * yes the name or the username 
  * will we show the full info of the user 
    * his email, username, and bio 
  * will they be able to edit info 
    * yes user can change the name or the email
  * will they be able to sign out
    * yes we can have a button for logging out
## Acceptance Criteria
 1. Given that the user is signed in to his profile 
       * User has an input to enter his name or nickname for the profile 
       * User can edit his/her name and email
       * User can sign out 
       * User is able to sign out 
       	





