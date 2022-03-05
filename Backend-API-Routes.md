## Users
_Unregistered users can signup for an account _
* `POST /signup`

_Registered users can login_
* `POST /login`

_Logged in users can logout_
* `POST /logout`

## Notes
_Users can create, view, edit, and delete notes_

* `GET /api/users/:userId/notes/:noteId`
* `POST /api/users/:userId/notes`
* `PATCH /api/users/:userId/notes/:noteId`
* `DELETE /api/users/:userId/notes/:noteId`

## Notebooks
_Users can create, view, edit, and delete notebooks_

* `GET /api/users/:userId/notebooks/:notebookId`
* `POST /api/users/:userId/notebooks`
* `PATCH /api/users/:userId/notebooks/:notebookId`
* `DELETE /api/users/:userId/notebooks/:notebookId`

## Tags
_Users can create, view, edit, and delete tags_
* `GET /api/users/:userId/tags/:tagId`
* `POST /api/users/:userId/tags` 
* `PATCH /api/users/:userId/tags/:tagId` 
* `DELETE /api/users/:userId/tags/:tagId`


