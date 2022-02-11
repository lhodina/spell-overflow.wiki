# User-facing routes

## /login
### Log In Page
This page displays a log in form
* GET /login
* POST /login
## /signup
This page displays a signup form.
### Sign up page
* GET /signup
* POST /signup
## /
This page displays the ten most recent questions, as well as a navigation bar with login/signup or logout buttons. Each question has an update and delete button if it belongs to the currently logged in user. Logged in users can click on the question (will redirect) to view the answers on this page.
* GET /
* GET /search
* GET /questions/:id
* DELETE /questions/:id
* GET /questions/new
## /questions/new
This page displays a form with which a logged in user can craft a new question, as well as a navigation bar with login/signup or logout buttons.
* POST /questions
* GET /
## /questions/:id
This page displays individual questions with associated answers and votes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the question, this page also displays an update and delete button. 
* GET /questions/new
* GET /answers/new
* DELETE /questions/:id
* DELETE /answers/:id
* GET /questions/:id/edit
* GET /answers/:id/edit

### API routes: 
* POST answers/:id/upvote
* POST answers/:id/downvote
## /answers/new
This page displays a form with which a logged in user can answer a question, as well as a navigation bar with login/signup or logout buttons. 
* POST /answers
* GET /questions/:id
## /answers/:id/edit
This page displays a form with which a logged in user can edit an answer, as well as a navigation bar with login/signup or logout buttons. 

* POST /answers
* GET /questions/:id

## /questions/:id/edit
This page displays a form with which a logged in user can edit a question, as well as a navigation bar with login/signup or logout buttons. 

* POST /questions
* GET /questions/:id


## /search
This page displays search results 

* GET /questions/:id
* GET /
* GET /questions/new
* GET /search


