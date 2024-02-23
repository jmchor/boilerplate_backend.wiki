## No Auth Queries

### `allProjects`
Makes sense to be able to just see all projects. This is intended for scrolling and specifically searching
### `allArticles`
Same principle - in addition, in an advanced version, articles can be liked for general collection
### `findArticle`
Mostly for the open search to find an article (maybe by tags as well?

## Auth Queries

### `findProject`
Finding a project for the use of a) editing it (metadata) and b) working on the included kanban
### `currentUser`
That's you! Used for validation and information on the frontend
### `myProjects`
Your projects from your perspective - everything you worked on so far.

## No Auth Mutations

### `createUser`
The signup function

### `login`
the login function which will create a json web token (if the password and email or username are correct) and store it in a httpOnly cookie

## Auth Mutations

### Projects
#### `createProject`
Every logged in user can create a project, which will have specific variables to select from, and will create a Kanban board by default
#### `editProject`
Only metadata can be edited here (in the MVP version): Title and description
#### `deleteProject`
Will delete the project

### Articles
#### `createArticle`
Creates an article when logged in
#### `editArticle`
This.
#### `deleteArticle`
This.

### Kanban
Since the Kanban board will be a function based on React Drag and Drop, I'll have to see how editing works.
#### `deleteKanban`
Cause why not.

### User
#### `editUser`
Here every user can update their email and username. Needs to be unique, and in the case of email, not malformed.
#### `updatePassword`
Requires the old password.
#### `deleteUser`
Requires the current password.