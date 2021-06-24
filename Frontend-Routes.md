## User-facing routes
# `/login`
**Log in page**

This page displays a log in form

- GET /login
- POST /login

# `/signup`
This page displays a signup form.

**Sign up page**
- GET /signup
- POST /signup

# `/`
This page displays some hiking trails, as well as a navigation bar with login/signup or logout buttons. Each hiking trail has an visited button if it belongs to the currently logged in user. 
- GET /
- POST /trails/:id/visited

# `/trails`
This page displays a form with which a logged in user can craft search for new trails to add to their visited list.

- POST /trails

# `/trails/:id`
This page displays individual hiking trails with associated a review and visited, as well as a navigation bar with login/signup or logout buttons. If the logged in user has visited the trail, it will display visited as well as an option to see reviews. Logged in users can update the review or delete it from their list

- GET /trails/:id
- POST /fauxtweets/:id/review
- DELETE /fauxtweets/:id/review


# `/trailist`
this page display all the different trails that you have created in a list form. The user is able to click on the trailist they want to access and see their added trails for that trailist.

- GET /trailist/:id


- GET/trailist:id