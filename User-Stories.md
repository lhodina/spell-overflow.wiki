## Users

### Create
- As an unregistered and unauthorized user, I want to be able to add myself as a new user to Spell Overflow by filling out a sign-up form.
- When I'm on the /signup page:
  - I would like to be able to enter my first name, last name, email, username, and password
  - I would like to be able to set a profile picture.
  - I would like the website to log me in upon successful completion of the sign-up form.
    - So that I can start asking and answering questions
- When I enter invalid data on the sign-up form:
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data 

### Read
- As a logged in user, I want to be redirected to view my profile, as well as having the option to view the profiles of others, including questions and answers
- As a logged out or unregistered user, I want to be able to search and view questions and answers
- As a registered and unauthorized user, I want to be able to access the log in to the website via a log-in form.
- When I'm on the /login page:
  - I would like to be able to enter my email and password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the sign-up form.
    - So that I can seamlessly access the site's functionality
- When I enter invalid data on the log-in form:
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Update
- As a logged in user, I want to be able to edit my user profile so that I can keep my information up to date, including my bio and statistics

### Delete
- As a logged in user, I want to be able to permanently remove my account, including all my questions and answers
I want to be redirected to the home page as a guest

## Questions
### Create Questions
- As a logged in user, I want to be able to post new questions.
- When I'm on the /new-questions page:
  - I can write and submit a new question.
    - So that I can ask others for help answering my questions.
  - I can write a title for my question
    - So that others can easily find my question
  - I can write a description for my question
    - So that I can provide more information about my question and others will be able to understand the question better.
  - I can add up to 3 pictures into the question description
    - So that I can provide more info/context to my question so others can understand the question better.
  - (Bonus) I can add tags 
    - So that my question can be found a different way and reach more people

### Viewing questions
- As a logged in or logged out user, I want to be able to view a selection of the most recent questions.
- When I'm on the /questions page:
  - I can view the ten most recently posted questions.
    - So that I can read and interact with other users’ questions.
  - I can view the question title and some of its description. 
    - So that I can quickly see what the question is about and if it’s relevant to me
  - I can view how many answers the question has already and how many votes 
    - So that I can see how popular a question is and if I can add anything helpful to it
- As a logged in or logged out user, I want to be able to view a specific question and its associated answers, upvotes, and downvotes.
- When I'm on the /questions/:id page:
  - I can view the content of the questions, as well as the associated answer and votes.
    - So that I can read and interact with the question and add my own thoughts if I want.

### Updating questions
- As a logged in user, I want to be able to edit my questions by clicking an Edit button associated with the questions anywhere that question appears.
- When I'm on the /questions, /questions/:id, or /users/:id/questions pages:
  - I can click "Edit" to make permanent changes to questions I have posted.
    - So that I can fix any errors I make in my questions.
  - I can click “Edit” to post an update on the question
    - So that I can inform others if I have tried their solution and if it was successful

### Deleting questions
- As a logged in user, I want to be able to delete my questions by clicking a Delete button associated with the questions anywhere that question appears.
- When I'm on the /questions, /questions/:id, or /users/:id/questions pages:
  - I can click "Delete" to permanently delete a question I have posted.
    - So that if I no longer need a question answered it can be removed to save space and I won’t get notifications for it.

## Answers
- As a logged out user, I would like to read answers to questions.
- As a logged in user, I would like to be able to read answers, update answers that I posted, and delete answers that I posted.

### Create Answers
- Logged in users will see a button or link under the question to provide answers to questions. 
- The bottom of the answers will allow users to upload up to 3 images per answer to the statement. 
  - So I can better answer people's questions using both words and illustrations 
- Multiple answers will be stacked on top of each other
  - So users can see various viewpoints or ways of doing things.

### Read answers
- Both non-logged in and logged in users can see all answers to questions displayed below the question showing the answers answering the question.
  - So site visitors can find answers to magical questions.
- Answers sorted by most votes 
- Votes visible to all

### Updating answers
- Logged in users will see an edit link for their answer so they can edit their answer. 
- A pop-up box or section for their answer will be editable so the user can only change their answer. 
- Users will see a done or cancel link to finalize their edits. (if time permits, we can put the text “edited” next to their edited answers if they edited their answer).
  - So logged in users that find better ways or want to provide more specification for their answers can update their answers.

### Deleting answers
- Logged in users will see a link to delete their answer if they were the one who created the answer. 
- After clicking on the delete link, answer will be deleted and section will show “answer deleted”. 
  - So logged in users that answer questions and no longer want to display their answers can remove them.

## Votes
### Upvoting
- As a registered user, I would like to cast an upvote for an answer that I like or agree with.
- When I'm logged in and on a page with answer:
  - I can click on the up arrow next to an answer to raise the vote count.
    - So that I can show that I agree with the answer.

### Downvoting
- As a registered user, I would like to cast a downvote for an answer that I don’t like or disagree with.
- When I'm logged in and on a page with answer:
  - I can click on the down arrow next to an answer to lower the vote count.
    - So that I can show that I disagree with the answer.

### Updating vote
- As a registered user, I would like to change a vote for an answer that I previously voted on.
- When I'm logged in and on a page with an answer that I’ve voted on:
  - I can click on the other arrow from what I previously clicked to change my vote.
    - So that I can change my mind about voting.

### Removing vote
- As a registered user, I would like to remove a vote for an answer that I previously voted on.
- When I'm logged in and on a page with an answer that I’ve voted on:
  - I can click on the arrow that I previously clicked to remove my vote.
    - So that I can change my mind about voting.

## Search
### Create
- As a registered or unregistered user, I would like to search for questions 
- When I'm logged in or logged out and on any page
  - I can click on the search bar and input a search term
    - So that I can find a question/topic that I am looking for

### Read
- When I'm logged in or logged out and on a search result page
  - I can see relevant search results
    - So that I can find questions/answers I am looking for