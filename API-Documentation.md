## API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Trailshelves
A logged-in user can add or remove from their list of trails with visible confirmation without causing a refresh/redirect.

- POST /api/trailshelve/:id/trails/:id/add
- DELETE /api/trails/:/delete
- PUT /api/trailshelve/:id/edit

## Trail List
A logged-in user can add or remove from their list of Trail Lists.
- POST /api/trailShelves/:id/add
- DELETE /api/trailShelves/:id/remove
