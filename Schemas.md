# Userschema
```javascript
{
    username: String,
    password: String,
    email: String,
    salt: String,
    firstname: String,
    lastname: String,
    imageUrl: String,
    recovery: {
        uuid: String,
        date: Date
    }
}
```
Username has to be unique. email has to be unique. imageUrl will contain a link to the users profilepicture. 
Recovery is used to recover a lost password.

# ProjectSchema
```javascript
{
    name: String,
    code : String,
    description: String,
    collaborators : [String],
    leader: String,
    startDate: Date,
    deadline: Date,
    standardStates: [String],
    uniqueLinks: [String]
}
```
Name, code, standardstates and description are required. Code cannot be changed after it is set. collaboraters is an array of userIds, stored as strings. Leader, startdate, and uniqueLinks are system generated. Uniquelinks is used in the process of registering a user with a specified project. After the registration is complete one of the uniquelinks will be consumed and the user will be added to the project.

# Boardschema
```javascript
{
    name: String,
    description: String,
    deadline: Date,
    projectId : String,
    states: [String]
}
```
Name, description, projectId and states are required. ProjectId cannot be changed. Deadline is optional.

#TaskSchema
## task
```javascript
{
    title: String,
    description : String,
    boardId: String,
    projectId: String,
    creator : String,
    identifier: String,
    important: Boolean,
    deadline: Date,
    state: String,
    assignee: String,
    comments: [commentSchema]
}
```
title, description, boardId, projectId, important and assignee are required. Identifier, creator and state are system generated values. Identifier and projectId cannot be changed. Comments is an array of the commentschema, documented below.
## comment
```javascript
{
    userId: String,
    comment: String,
    timeStamp: Date
}
```
Only comment is required. UserId and timestamp are system generated. UserId is just the string of the id. 
# Notifications
```javascript
{
    subjectDescriptor: {
        taskId: String,
        projectId: String,
        boardId: String,
        userId: String
    },
    description: String,
    timeStamp: Date,
    type: String,
    subjectType: String
}
```
SubjectDescriptor holds the relevant IDs. 2 of which are always present: UserId and projectId. BoardId is only present when it involves aboard or a task. TaskId is only present when it involves a task.
Description is a system generated string. It always starts with " has ...". You need to place the username or firstname in front of it, depending on your preference. When you get a notification the userId will be replaced by a user object. See the routes documentation for more information. timeStamp is a date of when the notification was created. Type will be either "CREATE" or "UPDATE" and describes what action was performed. SubjectType is used to describe on what object the action was performed. This is limited to 3 values: "PROJECT", "BOARD", or "TASK".