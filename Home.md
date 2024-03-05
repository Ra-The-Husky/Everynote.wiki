Welcome to the Everynote wiki!
# Notebooks


### Notebook Actions
1. **View Notebooks**
   - Users should be able to view all of their notebooks.

2. **Create New Notebooks**
   - Users should be able to create new notebooks.

3. **Update Notebooks**
   - Users should be able to update their notebooks.

4. **Delete Notebooks**
   - Users should be able to delete their notebooks.

## Notes

### Note Actions
1. **View Notes**
   - Users should be able to view all notes inside of their notebooks.

2. **Create New Notes**
   - Users should be able to create new notes inside of a notebook.

3. **Update Notes**
   - Users should be able to update their notes.

4. **Delete Notes from Notebook**
   - Users should be able to delete their notes from a notebook.

## Tasks

### Task Actions
1. **View Tasks**
   - Users should be able to view all tasks they created.

2. **Create New Tasks**
   - Users should be able to create new tasks.

3. **Update Tasks**
   - Users should be able to update their tasks.

4. **Delete Tasks**
   - Users should be able to delete tasks they created.

## Tags

### Tag Actions
1. **View Tags on Note**
   - Users should be able to view all tags on a note.

2. **Add Tags to Note**
   - Users should be able to add a tag to a note.

3. **Delete Tags from Note**
   - Users should be able to delete a tag from a note.

## Bonus: Filter

### Filtering System
- **Filter by Tag and/or Notebook**
  - Users should be able to filter out their notes by tag and/or notebook.
  - Users should be able to view the results of their filter.

![Everynote_Schema](https://github.com/Ra-The-Husky/Everynote/assets/56526603/72ea4324-f70b-46e8-88f7-7a788e87b671)

# User Stories
## Login/Sign-Up:

As a new user, I want to be required to login or sign up in order to access the website.

As a new user, I want the sign up form to include username, email, password, and confirm password fields.

As a new user, I want the sign up to have strong password requirements and validations.

As an existing user, I want to be able to login in to my account, using either my username or email along with my password.

As an existing user, I want the login form to include validations to inform me if I enter my credentials incorrectly.


## General:

As a user, after successfully logging in, I want to be redirected to the main page of my account.

As a user, I want the main page of my account to include an overview of all my notebooks, notes, and tasks.

As a user, I want the overview page of my account to initially display my most recent items.

As a user, I want navigation elements present so I can access all the notes/tasks I've previously created.

As a user, I want to be able to navigate all my content by individual notes, notebooks, or tasks.

As a user, I want the overview page to be replaced by the content I selected in the navigation.


## Notebooks:

As a user, I want to see a create new notebook button in the navigation pane

As a user, upon clicking the create new notebook button I want a modal to appear to allow me to name my new notebook.

As a user, I want to be able to rename previously created notebooks.

As a user, I want to be able to delete notebooks that I no longer need.

As a user, I want all the notes within a notebook to be deleted when that notebook is deleted.

As a user, I want to be able to reassign notes to a different notebook.


## Notes:

As a user, I want to see a create new note button when viewing a notebook

As a user, upon clicking the create new note button I want a modal to pop up that allows me enter the title and main content for the note I'm creating.

As a user, upon submitting a new note I want it be entered into the notebook I'm currently in.

As a user, I want the title field to be required when creating a note.

As a user, I want to be able to edit a note that I've previously created.

As a user, I want to be able to delete a note that I no longer need.


## Tags:

As a user, I want to be able to create new tags to be able better organize my notes.

As a user, I want to be able to assign a tag to a note.

As a user, I want a note to be able to have multiple tags assigned to it.

As a user, I want tags to have a reasonable length limit.

As a user, I want to be able to remove a tag from note.


## Tasks:

As a user, I want to be able to create new tasks.

As a user, I want my tasks to include a title and a list of tasks with checkboxes next to them.

As a user, I want to be able to check off tasks that have been completed.

As a user, I want my completed tasks to be visually checked off on my tasks list, indicating they've been completed.


## Filter (bonus):

As a user, I want to be able to search my notes filtered by tags that have been assigned to them and/or the notebook they belong to.

As a user, I want to be able to clear any filter options I currently have selected.