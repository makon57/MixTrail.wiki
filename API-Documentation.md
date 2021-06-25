## API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
## Review
A logged-in user may Create or Delete a hiking trail review without causing a refresh/redirect
- POST /api/trails/:id/review
- DELETE /api/trails/:id/review
## Trails
A logged-in user can add or remove from their list of trails with visible confirmation without causing a refresh/redirect.
- POST /api/trails/:id/add
- POST /api/visited/:id/remove
- DELETE /api/trails/:id/add
- DELETE /api/visited/:id/remove
## Trail List
A logged-in user can add or remove from their list of Trail Lists.
- POST /api/trailShelves/:id/add
- DELETE /api/trailShelves/:id/remove