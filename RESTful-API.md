| Path | HTTP Verb | Meaning| Templates |
|------|-----------|--------|-----------|
| /users/ | POST | Create a new user and insert into our users table, logs in the user, handle errors gracefully | Display sign-up.pug |
| /users/token/ | POST | Upon successful login create a token, saves the user token to the local storage, redirect to the home page, display a welcome message including the username that persists after login is successful, handle errors gracefully | |
| /users/userId/lists | GET | Get an HTML-based list of all of our user's lists | | 
| /users/userId/lists | POST | Create a new list, new list must be associated with current user | |
| /users/userId/lists/listId | GET | Display list.Id with all tasks associated with this list | |
| /users/userId/lists/listId/edit | GET | Display a form to edit the name of the list | |
| /users/userId/lists/listId | PATCH | Update the listName with the submitted details | |
| /users/userId/lists/listId/delete | DELETE | Delete the list with the id of list.id | |
| /users/userId/lists/listId/tasks | GET | Display all of the tasks which are related to this specific list | |
| /users/userId/lists/listId/tasks | POST | Create a new task and associate it with the current list | |
| /users/userId/lists/listId/tasks/taskId | GET | Display contents of the task | |
| /users/userId/lists/listId/tasks/taskId/edit | GET | Display a form to edit the task and it's contents | |
| /users/userId/lists/listId/tasks/taskId | PATCH | Update the task with the submitted details | |
| /users/userId/lists/listId/tasks/taskId/delete | DELETE | Delete the task with the id of tasks.id | |





