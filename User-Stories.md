# User Stories

*
*
*
*
*
*
*
*
*

# User Stories Bonus Goals
*
*
*

## _Authorization_
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions
* How will a user login?
  * User will login via email or username and password
* What routes should we use for login?
  * POST: log in user
  * DELETE: log out user
  * GET: restore session user
* Where should the user be redirected after login?
  * Splash page with updated Navigation Bar
* What will be different on the home view for the logged in user vs not logged in?
  * The Navigation Bar will give the option to sign up or log in if there is no user in session
* What happens if the user doesn't exist/enters bad credentials?
  * Display the message "Invalid credentials. Please try again."
* How will we protect from cross-site request forgery?
  * We will use the csurf package
* Will we allow OAuth authentication via a third party?
  * Not yet -- definitely in a future story
* Should this story include allowing a user to reset their password?
  * Not yet -- maybe in a future story

### Acceptance Criteria
**Given** that I'm a logged-out user and

1. When I'm on the / route and click "Log In"
    * Then there will be a login modal with an email or username and password field and a "Log In" button to submit the form.
2. When I try to fill out the form with an invalid email/password combination and click the "Login" button
    * Then at the bottom of the form, I will see a message "Invalid credentials. Please try again."
3. When I try to fill out the form with a valid email and password and press the "Log In" button
    * Then I will stay on the home page, the modal login form will disappear, and the nav bar will update.
4. When I try to click browse pets
    * Then I will be rerouted to a search page with a list view of pets without the ability to view full details
**Given** that I am a logged-in user

1. When I refresh a page
    * Then I will still be logged in and stay on that page
2. When I try to click browse pets
    * Then I will be rerouted to a search page with a list view of pets and all their details, plus profile access

## _Sign-Up_
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access Sangha.

### Questions
### Acceptance Criteria

## _Navigation Bar_
### Questions
### Acceptance Criteria

## _Search Classes_
### Questions
### Acceptance Criteria

## _Class/Booking Page_
### Questions
### Acceptance Criteria

## _Create a Class_
### Questions
### Acceptance Criteria

## _Messaging_
### Questions
### Acceptance Criteria

## _Reviews_
### Questions
### Acceptance Criteria

## _Follows_
### Questions
### Acceptance Criteria

## _Create a Retreat_
### Questions
### Acceptance Criteria

## _Google Maps - Search_
### Questions
### Acceptance Criteria