After logging in, a user is able to **create** new projects. In the application, projects is just a collection of boards. These boards will contain the different tasks that need to be done in Projects. Boards can be created based on Sprints (if you want to work as Scrum) but can also be divided in categories: e.g. Board for Database tasks, Front-end Tasks, REST API Tasks, etc.

When the user creates a Project, he will be the **owner** and administrator of that project (leader). That will give him some extra rights. A project owner is the only person able to add collaborators to a project. A collaborator is a user (known in the system) that can be assigned to a task in a board in the project.

Every project has a _name_, a _short code_, _description_, and a _deadline_ (optional). The project owner can **change** the deadline of the project. The **shortcode** should be unique and is used for referencing back to the project. Example: name = Collaboration Tool, short name = CT. We need the short name for generating the name of tasks. Every task will have the project short name and a counter. The first task in the CT project will have the identifier CT-1. This will make the identifier of the task unique but readable.

When a user logs in he should see a **list of projects** on which he is collaborating and/or a list of project

project schema looks like this: 
```
{
    name: String,
    description: String,
    collaborators : [String],
    leader: String,
    startDate: Date,
    deadline: Date,
    standardStates: [String]
}
```
name and description are required. collaborators is an array of Strings, these should be userIds. leader and startdate are automaticly assigned on creation of a project. You cannot change the startdate. deadline is not required and can be adjusted later. States can be custom made or standard. The standard states are: Not started, In progress and Done.