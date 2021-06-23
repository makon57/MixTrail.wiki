# User Story 1: Login
- As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

**Questions for Developing Acceptance Criteria**

1. Will the user enter a username or an email address to login?
 User will login via email and password
2. What routes should we use for login?
 User will login via /login route
3. Where should the user be redirected after login?
 User will be redirected to the / homepage
4. Will we allow OAuth authentication via a third party?
 Not yet -- maybe in a future story
5. What happens if the user doesn't exist yet?
 Display the message Invalid Login :( please try again.
6. What happens if the user enters the wrong password?
 Display the message Invalid Login :( please try again.
7. Should this story include allowing a user to reset their password?
 Not yet -- maybe in a future story
8. Should logging in use session-based or use token-based authentication?
We will use token-based auth for now

**Acceptance criteria**
1. Given that I'm a logged-out user and
When I'm on the /login route
Then there will be a login form with an email and password field and a "Login" button to submit the form.
2. When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
Then at the top of the form, I will see a red message Invalid Login :( please try again.
3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
Then at the top of the form, I will see a red message Invalid Login :( please try again.
4. When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
Then I will be redirected to the homepage at the / route.
5.Given that I am a logged-in user
When I refresh the homepage at the / route
Then I will still be logged in
6.Given that I am a logged-out user
When I try to navigate to the homepage at the / route
Then I will be redirected to the /login route

# User Story 2: Sign Up
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access this awesome website.

**Questions for Developing Acceptance Criteria**

1. How long should the user session last?
Last until official log out 
2. What information are we collecting from the user?
Name, email, username, password
3. What does the UX like? What does the form look like? How simple is it?
Simple, clean, readable 
4. Where should the user be redirected after signup?
Homepage
5. What happens if the user has signed up previously? (what makes a user unique?)
Then at the top of the form, I will see a red message "user already exists" :( please log in/ *forgot password.
6. What are the password requirements?
1 capital letter, 1 symbol, minimum 8 characters 
7. What happens if the user's password isn't strong enough?
Then at the top of the form, I will see a red message "password too weak" :(
8. Do we need a confirmation email?
Welcome email upon sign up 
What routes should we use for sign up?
/sign-up
Are we allowing sign up via OAuth?
Maybe later

# Demo login User:
As a demo user, they are able to try out the site with a demo user login via a single button click on the login and signup form, so that they can browse listed trails on MixTrails without having to go through the trouble of creating a new account.

# View Trails
**Questions**

Does the user need to login to see a list of all listed trails ?
No, a list of all parks is available to all users
How does each park represent?
For each park there's a div with an image that represents the park
What are actions available on parks images?
On the click of the icon user would be redirected to /parks/:id(\d+)
Is there other ways to see the whole list?
On the navbar on every page, there's a link to / homepage
Acceptance Criteria
When going to / homepage
Then show the grid of images representing each park
When clicking on the image
Then redirect to /parks/:id(\d+), with specific park details

