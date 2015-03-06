Users of the tool should be **notified** of changes in their projects. All notifications are listed in the dashboard as an **endless feed** (user needs to click more to load older items, if possible automatically load when scrolling). A user needs to be able to **mark** a notification as **read**. Opening the notification (results in opening the entity linked to the notification) will also mark the notification as read.

Notifications should be received when:
* **A task changed state** (creator and assignee) [opens task]
* **A project has been changed** (collaborators) [opens project]
* **A boardhas been changed** (collaborators) [opens board]
* **A deadline has been reached** (collaborators) [opens project or board]
* **Assigned to a task** (creator and new assignee) [opens task] MAIL

All notifications are send **internally** and as **mail**. The user is able to change the settings of every type of notification listed above. By default we only send a mail when the user is assigned to a certain task.

When a user creates an issue and directly assigns it to another user, a notification is send.