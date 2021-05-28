#  API-ROUTES

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Answer
* A logged in user may respond to a question without causing a refresh or a redirect 
  * `POST /api/questions/:id `

<br>

## Up and Down votes
* A logged in user can up or down vote an specific question or answer that they found impactful. 
  * `POST /api/questions/:id/votes`
  * `POST /api/questions/:id/answers/:id/votes`
  * `DELETE /api/questions/:id/votes`
  * `DELETE /api/questions/:id/answers/:id/votes`