WatchIt, a Jira issue tracker clone, is a bug tracker application that allows users to create bug tickets and groups. Users can then optionally assign a bug ticket to one assignee from a given list of assignees. The assignment of a bug to a group is mandatory; there must be at least one group in existence in order to create a new bug. Once a bug ticket has been completed, it can be marked as completed, and optionally removed from the database. 

## AUTHENTICATED USER

### Create, Read, Update, and Delete Bug Tickets
- Logged in users can create bug tickets
   - the user can click a button which will pop up a modal form to create a bug ticket; the user must assign their ticket to an existing group.  The user can optionally assign their ticket to an existing assignee
   - bug tickets marked with a short green vertical bar on the right-hand side indicate tickets that that logged in user has created themselves.
- Logged in users can update any bug tickets
   - the user can click on an existing bug ticket which will pop up a modal to allow them to update that ticket
- Logged in users can delete only their own bug tickets
   - the user can click on an existing bug ticket which will pop up a modal to allow them to delete that ticket

### Create, Read, Update, and Delete Groups
- Logged in users can create groups
   - the user can click a button which will pop up a modal form to create a group
- Logged in users can update a group by adding or removing bug tickets to and from that group; they can also update that group's name
   - the user can click on a button which will pop up a modal that they can use to update the group
- Logged in users can delete a group only if that group does NOT contain any bug tickets
   - if the group does NOT contain any bug tickets, the group can be deleted

# ADMIN USER HAS FULL CRUD PRIVILEGES

## The DEMO user will have all normal user privileges