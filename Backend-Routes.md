## Root page
* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up 

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `notebooks`
* `GET /api/notebooks` - get all of user's notebooks
* `POST /api/notebooks` - create a new notebook
* `PATCH /api/notebooks/:id` - edit notebook name
* `DELETE /api/notebooks/:id` - delete notebook
  * Will need some logic to prevent user from deleting their last notebook
* `GET /api/notebooks/:notebook_id/notes` - get all notes in a given notebook

### `notes`
* `GET /api/notes` - get all of user's notes under heading "All Notebooks"
* `GET /api/notes/:id` - get a note
* `PATCH /api/notes/:id` - edit a note
* `DELETE /api/notes/:id` - delete a note
* `POST /api/notebooks/:notebook_id/notes` - create a note in given notebook
* `GET /api/notes/:note_id/tags` - get all tags associated with a given note

### `tags`
* `GET /api/tags` - get all tags
* `GET /api/tags/:id` - get a particular tag
* `POST /api/tags` - create a new tag
* `PATCH /api/tags/:id` - edit a tag
* `DELETE /api/tags/:id` - delete a tag
* `GET /api/tags/:tag_id/notes` - get all notes associated with a given tag