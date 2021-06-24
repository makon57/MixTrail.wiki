#  Login
- As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions

1. Will he user enter a username or an email address to login?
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
   We will use session-based auth for now

### Acceptance criteria
1. Given that I'm a logged-out user and
* When I'm on the /login route
*Then there will be a login form with an email and password field and a "Login" button to submit the form.
2. When I try to fill out the form with an invalid email and password combination and press Enter or press the 
  *  "Login" button
* Then at the top of the form, I will see a red message Invalid Login :( please try again.
3. When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the 
    *  "Login" button
*      Then at the top of the form, I will see a red message Invalid Login :( please try again.
4. When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
    *  Then I will be redirected to the homepage at the / route.
5.Given that I am a logged-in user
* When I refresh the homepage at the / route
* Then I will still be logged in
6.Given that I am a logged-out user
* When I try to navigate to the homepage at the / route
* Then I will be redirected to the /login route

# Sign Up
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access this awesome website.

### Questions 
Will the user enter a username and an email address to signup?
* yes
Will we confirm their password during signup?
* yes
What routes should we use for signup?
* action="/sign-up"
Where should the user be redirected after signup?
* redirect "/"
Will we allow OAuth authentication via a third party?
* maybe in the future.
What happens if the user with the username or email already exists?
* Gives error message "User Already Exists"
What happens if the user enters the wrong password confirmation?
* Gives specific error message "Invalid password validation. Please try again"

###  Acceptance Criteria
Given that I'm a user who has not signed up yet and
When I'm on the / route
Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form on the sidebar.
When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
Then at the top of the form, I will see a red message User with that email or username already exists.
When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
Then at the top of the form, I will see a red message Password must be at least 6 characters long.
When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
Then I will be redirected to the homepage at the / route.
Given that I am a user that just signed up
When I refresh the homepage at the / route
Then I will still be logged in




# Demo login User:
As a demo user, they are able to try out the site with a demo user login via a single button click on the login and signup form, so that they can browse listed trails on MixTrails without having to go through the trouble of creating a new account.

Questions
What pre-existing data would be available for the demo user?
Custom route, some trails saved into trailList, and some reviews.

# View Trails
**Questions**

1. Does the user need to login to see a list of all listed trails ?
* No, a list of all trails is available to all users
2. How does each trail represent?
* For each trail there's a div with an image that represents the trails
3. What are actions available on trails images?
* On the click of the icon user would be redirected to /trails/:id(\d+)
4. Is there another way to see the whole list?
* On the navbar on every page, there's a link to / homepage

### Acceptance Criteria
When going to / homepage
Then show the grid of images representing each trail
When clicking on the image
Then redirect to /trails/:id(\d+), with specific trail details

# View details of each trail 
As a user authorized or not I want to see each trail's details.

### Questions
1. Are trail details available to unauthorized users?
* Yes
1. How can I access trail information?
Clicking on the trail image on the homepage or going to /trails/:id(\d+) page
1. What information is available
* Trail name, location, description, average rating, reviews

### Acceptance Criteria
1. When provided id in /trails/:id(\d+) is invalid
* Then show 404 error
**For logged-out user**
2. When logged-out user visit's trail's page
* Then show trail name, state, description, average rating, reviews list
* And show the rate panel
* And show the Leave Review button
3. When rate panel activated (one of the stars clicked)
* Then redirect to /sign-in page
* When the Leave Review button activated
* Then redirect to /sign-in page
**For logged-in users**
4.When logged-in user visit's trails page
* Then show trail name, state, description, the average rating
* And show reviews list with user's reviews first and the rest of reviews ordered by date
* And show rate panel
* And show drop-down menu with TrailLists to add this trail to
* And show the Leave Review form with textarea and submit button
5. When the trail was already visited
* Then show the Rate panel with proper class setting
6. When the trail wasn't yet visited
* Then to mark trail as visited rate the trail
* And the Review form has mandatory rate field

#View all TrailLists for the user 
For logged in users only
### Questions
1. What route is used?
/trailLists
2. What would a new user see?
* In the trailList there would be a list Visited and a button to add a new list
* Visited list is empty
What would users with many lists see?
* In the trailLists there would be a list Visited, followed by custom trailLists and a button to add a new trailList
* Visited list as selected.
### Acceptance Criteria
As a logged-out user
When navigating to "/trailLists"
* Then shows 404 page
As logged-in user
 When a new user's created
* Then trailLists are listed in the sidebar
* And only one trailList listed - Visited
* And no trailList added
* And the main area has a link "Add Trails" that redirects to / homepage
When the user has many trailLists
* Then trailLists are listed in the sidebar
* And Visited trailList is listed on top and is selected
* And custom lists are following in alphabetical order
* And each custom list would have a form with method DELETE and trailList "/trailList/:id(\d+)"
When trails marked as visited
* Then trails are listed in the main area
When no trails marked as Visited
* Then the main area has a link "Add trails" that redirects to / homepage
When clicking on the trailList name
* Then update the main area with trails assigned in the trail

# Create trailList
For logged-in users only
1. Questions
* Where can the user access the form to add a new trailList?
/trailList
Is form visible?
No, it's hidden until the Add trailList button is not clicked
**Acceptance Criteria**
When the Add trailList button clicked
Then show hidden form with field "TrailList name" and "Add trailList button"
And there should be hidden field _csrf on that field
And form has method POST and action /routes
When the form submitted with an empty field
Then show error message "Invalid name :( Try again"
When form submitted with route name longer than 150 characters
Then show error message "Name is too long :( Try again"
When route successfully created
Then add park name to the list and select it
And the main area has a link "Add parks" that redirects to / homepage

