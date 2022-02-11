# API Documentation
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Upvotes
- A logged in user may add one of their own upvotes, the vote total will increment(update) without causing a refresh/redirect.
   - POST /api/answers/:id/upvotes/

## Downvotes
- A logged in user may add one of their own downvotes, the vote total will decrement(update) without causing a refresh/redirect.
   - POST /api/answers/:id/upvotes/
