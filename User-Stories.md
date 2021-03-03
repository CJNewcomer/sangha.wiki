# User Stories

*[Authorization](https://github.com/CJNewcomer/sangha/wiki/User-Stories#authorization)
*[Sign-Up](https://github.com/CJNewcomer/sangha/wiki/User-Stories#sign-up)
*[Navigation Bar](https://github.com/CJNewcomer/sangha/wiki/User-Stories#navigation-bar)
*[Authorization](https://github.com/CJNewcomer/sangha/wiki/User-Stories#authorization)
*[Authorization](https://github.com/CJNewcomer/sangha/wiki/User-Stories#authorization)
*[Authorization](https://github.com/CJNewcomer/sangha/wiki/User-Stories#authorization)
*[Authorization](https://github.com/CJNewcomer/sangha/wiki/User-Stories#authorization)
*[Authorization](https://github.com/CJNewcomer/sangha/wiki/User-Stories#authorization)
*[Authorization](https://github.com/CJNewcomer/sangha/wiki/User-Stories#authorization)

# User Stories Bonus Goals
*[Authorization](https://github.com/CJNewcomer/sangha/wiki/User-Stories#authorization)
*[Authorization](https://github.com/CJNewcomer/sangha/wiki/User-Stories#authorization)
*[Authorization](https://github.com/CJNewcomer/sangha/wiki/User-Stories#authorization)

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
* Will the user enter a username and an email address to signup?
    * User will enter a username and email address to signup.
* Will we confirm their password during signup?
    * User will confirm the password through a confirm password field.
* What route should we use for signup?
    * The form will use a method of POST with an action of /api/user
* Where should the user be redirected after signup?
    * Splash Page with updated Navigation Bar
* What happens if the user with the username or email already exists?
    * Display error, "Username/Email already exists."
* What happens if the user enters the wrong password confirmation?
    * Display error, "Your passwords must match."
* How will we protect from cross-site request forgery?
    * We will use the csurf package
* Will any extra information be requested?
    * We will request user location (city, state, country)

### Acceptance Criteria
**Given** that I'm a logged-out user and

1. When I'm on the / route and click "Sign Up"
    * Then there will be a sign-up modal with an email or username and password field and a "Sign-Up" button
2. When I try to fill out the form with any invalid or non-unique information
    * Then at the bottom of the modal, I will see corresponding errors.
3. When I try to fill out the form with a valid username, email and password and press the "Sign-Up" button
    * Then I will be redirected to the splash page, the modal login form will disappear, and the nav bar will update.

## _Navigation Bar_
As a **logged-in** or **logged-out** user, I want to see a Navigation Bar at the top of the page, os I can navigate between pages and logout

### Questions
* What will the nav bar allow the user to do?
    * Navigate between pages and logout
* What links will there be in the nav bar?
    * Logged in:
        * Search Classes,Profile Dropdown
    * Logged out:
        * Log In, Sign Up
* What will be displayed on the user profile dropdown?
    * Username, profile, logout
* How will the nav bar allow a user to logout?
    * There will be an option to logout on the profile dropdown
* When a user clicks the logout button, what page will they be redirected to?
    * Splash Page

### Acceptance Criteria
**Given** that I am a logged-in user

1. When I click logout
    * Then the navbar will be updated, and I will be redirected to the Splash Page
2. When I click on "Search Classes"
    * Then I will be redirected via the href on the anchor tag to /classes.
3. When I click on "Profile"
    * Then I will be redirected via the href on the anchor tag to /users/:UserId(\\d+)

## _Search Classes_
As a **logged-in** user, I want to see a list of all classes available to me to book

### Questions
* How many classes will the user be able to see on the screen at a time?
    * All classes will be listed by type, ordered by date/time
* How will users narrow down the search criteria?
    * Filter classes by type, location, teacher, difficulty, in-person/virtual
* What information will users be able to see on the classes in the list?
    * Basic information including name, type, date/time, teacher, difficulty, description, price
    * The name/image of the class will have an anchor with an href to the detailed view of that class (/classes/:id(\\d+)).
* What route is used to view classes?
    * A GET request to /api/classes

### Acceptance Criteria
**Given** that I am a logged-in user

1. When I use the option to search classes
    * Then a list of all classes by type, ordered by date/time
2. When I click on a specific class
    * Then I will be redirect to /classes/:id(\\d+)


## _Class/Booking Page_
As a **logged-in** user, I want to view a specific class so that I can see its details and decide if I want to book and attend the class.

### Questions
* What information will available on the detailed class view?
    * Location, Teacher, Name, Type, Time/Date, Description, Price
* How can I message the teacher?
    * By clicking on the teacher's name

### Acceptance Criteria
**Given** that I am a **logged-in** user
1. When I am viewing a specific class
    * THen I will see the class at `/classes/:classId(\\d+)` that shows the details of the class and the option to book said class

## _Create a Class_
As a **logged-in** user that is a teacher, I want to add a new class or retreat, so that I may teach fellow teachers and my students and create community.

### Questions
* What route will be used to get to the "Create a Class" form/modal?
    * User will be directed to a "Create a Class" form via the `/classes/new` route
    * The form will use a method of `POST` with an action of `/api/classes`
* What fileds will be shown on the form?
    * Location, Teacher, Name, Type, Time/Date, Description, Price, option to upload image/video
    * `userId` will be set on the backend to id of user who is logged in and creating the class
* What happens when a user enters invalid credentials?
    * Display errors
* Where will we redirect a user after creating a class?
    * To that detailed view page of the newly created class (/classes/:classId(\\d+))
* What happens if a class already exists with the same name?
    * Classes can have the same name, type, and teacher, just as long as the Date/Time are not the same for multiple classes with same teacher
* How will we protect from cross-site request forgery?
    * We will use the csurf package

### Acceptance Criteria
**Given** that I am a **logged-in** user

1. When I fill in the create a class form with valid information
    * Then the new class appears listed
2. When I add invalid or missing information to the form and attempt to submit
    * Then the form validations fail and return me to the form with an error message.

## _Messaging_
As a **logged-in** user, I want to be able to message another user (student/teacher) so that I can communicate with them.

### Questions
* Who can a user (student/teacher) message?
    * Any other user by clicking on their name on the class page
* How would the user see messages the have already sent/received?
    * Via conversation on message page

### Acceptance Criteria
**Given** that I am a **logged-in** user

1. When I message another user
    * Then that message will appear in the other user's messages

## _Reviews_
As a **logged-in** user, I want to be able to create, edit, and delete a review of a class that I booked and attended

### Questions
* Is there a limit to how many reviews can be made/edited/deleted in a certain time frame?
    * As long as a user attended the class, made a review, and/or has a review, any amount of times

### Acceptance Criteria
**Given** that I am a **logged-in** user
1. When I create review for a class
    * Then that review will appear on that class' page
2. When I edit a review I created for a class
    * Then once I save and resubmit, the review will appear on that class' page
3. When I delete a review I created for a class
    * Then once I delete and click "ok" on the alert, the review will be delted forever

# User Stories Bonus Goals

## _Follows_
As a **logged-in** user, I want to be able to follow other students and teachers to be kept aware of their content and contributions

### Questions
### Acceptance Criteria

## _Create a Retreat_
As a **logged-in** user that is a teacher, I want to be able to create a retreat for fellow teachers and students.

### Questions
### Acceptance Criteria

## _Google Maps - Search_
As a **logged-in** user, I want to be able to pinpoint the exact location of a class/retreat and if there are any in my proximity 

### Questions
### Acceptance Criteria