## API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Trailshelves
A logged-in user can add or remove from their list of trails with visible confirmation without causing a refresh/redirect.

- POST /api/trailshelve/:id/trails/:id/add
- DELETE /api/trailshelve/:id/trails/:id/delete
- PUT /api/trailshelve/:id/edit
- POST /api/

## Trail List
A logged-in user can remove from their list of Trail Lists.

- DELETE /api/traillists/trail/:id/remove
- PUT /api/traillist/:id/update
