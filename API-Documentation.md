## API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
## review
A logged-in user may delete a hiking trail review without causing a refresh/redirct
- DELETE /api/visited/:id
## trails
A logged-in user can add or remove from their list of trails with visible confirmation without causing a refresh/redirect.
- POST /api/trail/:id/add
- POST /api/visited/:id/remove
- DELETE /api/trail/:id/add
- DELETE /api/visited/:id/remove