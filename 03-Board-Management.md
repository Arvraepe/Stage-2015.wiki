When the user has created a project, he can add one or more **boards** to it. These boards represent a container for tasks. The user can bundle the tasks as they like. Do they want to use a board for a Sprint? Or for a category? Every board has a _name_, a _description_, and an optional _deadline_ property. Only the owner of the project can change the properties a board. The name has to be **unique** in the context of the project it belongs to.

The board view will consist of three lists. The first list contains every task that is in the **Todo** state. The second list every task that is **In progress**. The last list will contain all the **Finished** tasks in the board. 

Users need to be able to change the state of a task through dragging and dropping the item from one list to another. Only the project owner can drag **every** task to everywhere. Otherwise only the task **creator** or **assignee** can change the state of a task.

When a user opens a project, he should see a list of boards. This list could be a horizontal bar at the top of the page. When a board is selected, the board is displayed on the page. 