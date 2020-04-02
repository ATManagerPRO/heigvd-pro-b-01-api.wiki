# Database model
![database](https://raw.githubusercontent.com/ATManagerPRO/heigvd-pro-b-01-api/develop/database/MLD.png)

# Integrity contraints
- A task can only be assigned to a user if the list is shared with other users
- A task can only be assigned to a user who has been invited to the todo list

# Deletion
- If a user deletes a list folder, its content (the todo lists) won't be deleted
- In order to keep track of the user's activity, the deletion of a todo list won't delete the todo elements. They will only be invisible to the user.
- A user should be able to actually delete a todo, i.e. not storing it for the statistics because he could easily falsify it by creating fake items.

## Miscellaneous
- the field `intervalValue` can either be 0, 1, 2 or 3 meaning respectively day, week, month or year.