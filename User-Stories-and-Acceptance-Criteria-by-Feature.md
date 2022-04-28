# F0: User Auth

### As an unauthenticated user, I am redirected to the splash / login / signup page
  - [ ] Unauthenticated visits are redirected to `/home`
  - [ ] Authenticated visits are not redirected to `/home`
### As any user, I can use the Demo User to try out the site.
  - [ ] There is a demo user button
  - [ ] Clicking the demo user button logs the user into the demo user account
### As a user, I can login to my account, so that I can access my boards, lists, and cards
  - [ ] Login Button Displays Login / Signup Modal
  - [ ] Successful login redirects user to `/dashboard`
  - [ ] Unsuccessful login displays error message
### As a user, I can logout.
  - [ ] Logout button displays for logged-in users
  - [ ] Clicking logout logs out user and redirects to `/home`
### As an unregistered user, I can sign up for an account.
  - [ ] Sign Up Button Displays Login / Signup Modal
  - [ ] Successful signup creates user, logs in, and redirects to `/dashboard`
  - [ ] Unsuccessful signup displays appropriate error messages

# F1: Boards

### As a logged-in user, I can create a board to organize my tasks into separate categories.
  - [ ] As a logged-in user, I can click a Create button to create a new board.
  - [ ] If you are not logged-in, you will be redirected to the login/signup page.
  - [ ] As a logged-in user, when I click the Create button I am brought to a form to fill out my board with a title.
### As a logged-in user, I can name or rename my board to reference it later.
  - [ ] As a logged-in user, I can click an Edit button to be brought to an Edit form.
  - [ ] The Edit form will allow the logged-in user to rename the title of the board.
### As a logged-in user, I can view a list of boards that I have created.
  - [ ] As a logged-in user, I can view my collection of boards via a sidebar navigation link called Boards.
  - [ ] The sidebar navigation link to Boards will display a grid layout of all the boards I have created and that have been shared with me
### As a logged-in user, I can delete a board that I have created to save myself from the cringe.
  - [ ] As a logged-in user, when I click my Edit button I am brought to the Edit form.
  - [ ] In the Edit form, I have a Delete Board button to remove the board from my boards collection.

### As a logged-in user, I can use a blank board or choose from a selection of templates to make my board unique.
  - [ ] As a logged-in user, when I click the Create button to create a new board the new board form will include a title field, and a list of templates.
  - [ ] If the logged-in user clicks on one of the templates, the form will show a preview of the template so that the user can make an informed decision for their board.


# F2: Lists & Cards

### As a logged-in user, I can see the lists on my boards
 - [ ] The correct lists are displayed on the board view page
 - [ ] The lists are displayed in the correct order
 - [ ] Board Page matches wireframe
### As a logged-in user, I can add a list to my boards
 - [ ] There is an Add List button in a list section
 - [ ] Clicking the Add List button opens a form for the title with confirm and cancel buttons
 - [ ] Clicking on the background clears and hides the form
 - [ ] Inputting a title and clicking the confirm button creates the list
 - [ ] The new list is the last list in the board
 - [ ] Clicking the confirm button without inputting a title displays an error message and does not create the list

### As a logged-in user, I can rename a list
- [ ] Clicking on the title of a list makes the title editable 
  - [ ] cursor:pointer on hover, with cursor:text on hover while editable.
- [ ] Clicking on the background confirms the edit
- [ ] If the title is deleted or only whitespace, the old title is displayed

### As a logged-in user, I can reorder a list
- [ ] A list can be dragged by the title to change the order.
- [ ] When dragged, the list tilts slightly and follows the cursor, and a placeholder shape is present in the column that the list will be dropped into if dropped.
- [ ] Dropping the list should modify the appropriate columns so that the list order persists on refresh or reload

### As a logged-in user, I can delete a list. 
- [ ] A delete button / 'X' icon is present in the top right corner of the list
- [ ] Clicking on the button deletes the list
- [ ] If the list has cards in it, a confirmation prompt should appear with "confirm delete" and cancel buttons, which should behave as expected.

# F3: Sharing Boards

### As a logged-in user, I can share my boards with other users, so that I can collaborate with them.
- [ ] When a logged-in user wants to share the board, they must own the board.
  - [ ] If the user isn’t logged in, they will be redirected to the login page.
  - [ ] If the logged-in user does not own the board, the Share button will not be visible to them.
- [ ] The Share button will open a modal for the owner of the board.
- [ ] After filling out the input field, the logged-in user can submit with a submit button.
- [ ] If the input is an invalid email or invalid username, then the Share Modal will deny the submission.
  - [ ] The Share modal will show an error asking the owner to use a valid email or username to share.

### As a logged-in user, I can see who has access to my boards.
- [ ] A logged-in user can view a list of users who have access to the board.
- [ ] Each member who has access will display their profile icon.

### As a logged-in user, I can revoke access from my boards.
- [ ] If the logged-in user owns the board, then the user can revoke access from users to their board.
- [ ] If the logged-in user does not own the board, then the user cannot revoke access from other users to the board.

# F4: Comments

### As a logged-in user, I can read comments for each card in case someone left some feedback or updates regarding the card.
- [ ] When a logged-in user clicks on a card, the user can view a list of comments posted underneath a brief description of the card.

  - [ ] If the user is not logged-in, they will be redirected to the login page.
- [ ] Each comment will include a body, the user, the user’s profile icon, and a date of when they commented.

### As a logged-in user, I can create comments on cards when I want to leave some feedback.
- [ ] If the user is not logged-in, they will be redirected to the login page.
- [ ] If the logged-in user wants to leave a comment, a comment input field will allow for text up to 300 characters.
- [ ] Once the user is satisfied with their comment, they can submit their comment with a Save button.
  - [ ] If the comment input field is empty, the comment input field will display an error asking the user to input a comment with 2 characters or more.

### As a logged-in user, I can edit my comments
- [ ] If the logged-in user wishes to update a comment, they must own the comment.
- [ ] If the user is logged-in and they own the comment, an edit button will display underneath each comment they leave.
- [ ] If the user clicks the edit button, the comment input field form will open and allow the user to edit their comment.
  - [ ] If they edit their comment to be shorter than 2 characters, the form will display an error asking the user to make their comment 2 characters or more.
- [ ] Once the user is satisfied with their edited comment, they can click the Save button and it will submit their edit.
- [ ] Once the edit is saved, the date will show an “(edited)” next to the timestamp.

### As a logged-in user, I can delete my comments
- [ ] If the user is logged-in and they own the comment, they can click the Delete button underneath their comment.
  - [ ] If the user is not logged-in, they will be redirected to the login page.
  - [ ] If the user does not own the comment, the delete button will not be visible to them.
- [ ] Once the user clicks the Delete button, the comment will be removed.

# Bonus 1: Board Settings

# Bonus 2: Board Templates
