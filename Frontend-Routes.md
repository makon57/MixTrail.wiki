## User-facing routes
# `/login`
**Log in page**

This page displays a login form with a regular login option, a demo login option, and access to sign-up for an account.

- GET /login
- POST /login

# `/signup`
This page displays a signup form.

**Sign up page**
- GET /signup
- POST /signup

# `/profile`
This page will display users personal created trailList's, name, email, published reviews.

**Profile**

- GET /profile
- POST /profile

# `/`
This page displays hiking trails, as well as a navigation bar with a logout button. There is also a button to create a trail list. Each hiking trail has a button that can be used to add to a new trail list. 
- GET /
- POST /trails/:id/

# `/trails/:id`
This page displays individual hiking trails with associated a review and visited, as well as a navigation bar with login/signup or logout buttons. if the logged-in user has visited the trail, it will display visited as well as an option to see reviews. Logged in users can update the review or delete it from their list

- GET /trails/:id
- POST /trails/:id/review
- DELETE /trails/:id/review
- PATCH /trails/:id/review
- POST /trails/:id/rate
- DELETE /trails/:id/rate
- PATCH /trails/:id/rate
 


# `/trailList`
this page display all the different trails that you have created in a list form. The user is able to click on the trailList they want to access and see their added trails for that trailList.

- GET /trailList/:id
- POST /trailList/:id
- DELETE /trailList/:id