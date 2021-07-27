WatchIt, a Jira issue tracker clone, is a bug tracker application that allows users to create bug tickets, groups, and assign bug tickets to groups, if they wish. Once a bug ticket has been resolved, it can be marked as completed, and optionally removed from the database. 

## AUTHENTICATED USER

### Create, Read, Update, and Delete Bug Tickets
- Logged in users can create bug tickets
   - the user can click a button which will pop up a modal form to create a bug ticket; the user can assign their ticket to an existing group, if they wish.  The user can also assign their ticket to an existing employee, if they wish
- Logged in users can update only their own bug tickets
   - the user can click on a bug ticket which will pop up a modal; if the user owns that ticket, they can update it
- Logged in users can delete only their own bug tickets
   - the user can click on a bug ticket which will pop up a modal; if the user owns that ticket, they can delete it

### Create, Read, Update, and Delete Groups
- Logged in users can create groups
   - the user can click a button which will pop up a modal form to create a group
- Logged in users can assign themselves to a group
   - the user can click on a button next to the group name which will pop up a modal; there, they can assign themselves to that group, if they wish
- Logged in users can update groups by adding or removing bug tickets
   - the user can click on a button next to the group name which will pop up a modal that they can use to update the group
- Logged in users can delete a group only if that group does NOT contain any active bug tickets
   - if the group does NOT contain any active bug tickets, the group can be deleted

# ADMIN USER HAS FULL CRUD PRIVILEGES

## The DEMO user will have all normal user privileges