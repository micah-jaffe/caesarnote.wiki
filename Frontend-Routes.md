### Main component organization:
* Root
  * App
    * Navbar
    * Main component
    * Footer

### Main components (routes defined in App)
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/notes`
  * `NotesIndex`
    * `NotesIndexItem`
  * `NoteForm`
* `/notes/:noteId`
  * `NoteForm`
  * `TagForm`
* `/notebooks`
  * `NotebookIndex`
    * `NotebookIndexItem`
* `/notebooks/:notebookId/notes`
  * `NotesIndex` -- filtered to only selected notebook
    * `NotesIndexItem`
  * `NoteForm` -- create new note in selected notebook
* `/tags`
  * `TagsIndex`
    * `TagsIndexItem`
* `/tag/:tagId/notes`
  * `NotesIndex` -- filtered to only notes containing selected tag
    * `NotesIndexItem`
  * `NoteForm` -- create new note with selected tag
