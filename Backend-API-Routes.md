## Users
_Unregistered users can signup for an account _
* `POST /signup`

_Registered users can login_
* `POST /login`

_Logged in users can logout_
* `POST /logout`

## Notes
_Users can create, view, edit, and delete notes_

* `GET /api/notes/:noteId`
* `POST /api/notes`
* `PATCH /api/notes/:noteId`
* `DELETE /api/notes/:noteId`

## Notebooks
_Users can create, view, edit, and delete notebooks_

* `GET /api/notebooks/:notebookId`
* `POST /api/notebooks`
* `PATCH /api/notebooks/:notebookId`
* `DELETE /api/notebooks/:notebookId`

## Tags
_Users can create, view, edit, and delete tags_
* `GET /api/tags/:tagId`
* `POST /api/tags` 
* `PATCH /api/tags/:tagId` 
* `DELETE /api/tags/:tagId`

## Shares
_Users can add and remove note sharing privileges with other users_
* `POST ` Need help structuring this...
* `DELETE` 
