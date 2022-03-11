## Sign Up

_**As an unregistered user, I want to be able to sign up for the website.**_

* When I'm on the /signup page:
     * I would like to be able to enter my email, first name, last name, and preferred password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form.

* When I enter invalid data on the sign-up form:
     * I would like the website to inform me of the validations I failed to pass.

## Log in

_**As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.**_

* When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-in form.
        * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass.

## Demo User / Public

_**As an unregistered and unauthorized user, I would like an easy-to-find demo user button on the /login pages that allows me to visit the site as a guest without signing up or logging in.**_

* When I'm on the /login page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionalities without needing to create credentials.     

## Log Out

_**As a logged in user, I want to log out via a log out button on the side bar.**_

* While on any page of the site:
    * I can log out of my account and be redirected to the login splash page.
        * So that I can easily log out to keep my information secure.

## Creating Notes

_**As a logged in user, I want to be able to create new notes.**_

* When I'm on the /notes page or the / page:
    * I can click a button that will redirect me to a newly created blank note.

## Viewing and Editing Notes

_**As a logged in user, I want to be able to view and edit new and already existing notes.**_

* When I'm on the /notes page or / page:
    * I can view and click on existing notes I wish to edit and will be directed to that note's edit page.
* When I'm on the /notes/:noteId page:
    * I can view and edit a note.
        * So that I can log information I wish to keep track of.

## Deleting Notes:

_**As a logged in user, I want to be able to delete notes.**_

* When I'm on the /notes/:noteId page:
    * I can click a delete button to permanently remove a note and be redirected to the home page.
        * So that I can remove notes I no longer wish to keep.
 
## Creating Notebooks

_**As a logged in user, I want to be able to create new notebooks.**_

* When I'm on the /notebooks page or / page:
    * I can click a button to create a new notebook. This button will redirect me to the notebook's newly created page.

## Viewing Notebooks

_**As a logged in user, I want to be able to view my notebooks.**_

* When I'm on the /notebooks page:
    * I can view all of my notebooks in a table that show me their titles and date of last update. Each notebook will list its notes and their titles and date of last update.

* When I'm on the /notebooks/:notebookId page:
    * I can view a list of the current notebook's notes titles and date of last update. 

## Editing Notebooks

_**As a logged in user, I want to be able to edit and update my notebooks.**_

* When I'm on the /notebooks/:notebookId page:
    * I can change the title of my notebook.
    * I can click a button that will create a new note in my notebook.
    * I can add an existing note to my notebook from a dropdown list of notes that have not been added to any other notebooks.

## Deleting Notebooks

_**As a logged in user, I want to be able to delete a notebook.**_

* When I'm on the /notebooks/:notebookId page:
   * I can click a button to permanently delete my notebook. It will note delete the notes contained in the notebook, but it will ensure they are no longer associated with the deleted notebook.

## Creating Tags

_**As a logged in user, I want to be able to add tags to my notes to further organize them.**_

* When I'm on the /notes/:noteId page:
    * I can add multiple tags to my current note.

## Viewing Tags

_**As a logged in user, I want to be able to see the tags I add to my notes.**_

* When I'm on the /notes/:noteId page:
    * I can view the tags added to my note.
* When I'm on the /notes page:
    * I can view the first two tags added to my note.

## Updating Tags

_**As a logged in user, I want to be able to change the tags I add to my notes.**_

* When I'm on the /notes/:noteId page:
    * I can change the name of my tag.

## Deleting Tags

_**As a logged in user, I want to be able to remove tags I no longer want.**_

* When I'm on the /notes/:noteId page:
    * I can delete a tag.

## Search (Bonus)

_**As a logged in user, I want to be able to search already existing note titles, notebook titles, and tags via a search bar.**_

* When on any page via the sidebar search input:
   * I can search one or more words and be returned up to 5 search results that match my query.
        *  So that I can easily find information without having to dig through notebooks.

## Rich Text Editing (Bonus)

_**As a logged in user, I want to have the ability to write notes with rich text editing.**_

* When I'm on the notes/:noteId page:
    * I can select options from the rich text editing bar to add styling to my notes.


## Auto Save (Bonus)

_**As a logged in user, I want to have the option of enabling autosave so that I do not lose my data if I forget to hit the save button.**_

* When I'm on the notes/:noteId page:
    * My note will automatically save the current status of my note with each new key change.


