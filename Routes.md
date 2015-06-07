#Index
######Userroutes
* [Register](https://github.com/Arvraepe/Stage-2015/wiki/Routes#register)
* [Login](https://github.com/Arvraepe/Stage-2015/wiki/Routes#login)
* [User exists](https://github.com/Arvraepe/Stage-2015/wiki/Routes#userexists)
* [Update user](https://github.com/Arvraepe/Stage-2015/wiki/Routes#userupdateuser)
* [Upload avatar](https://github.com/Arvraepe/Stage-2015/wiki/Routes#useruploadavatar)
* [Reset password](https://github.com/Arvraepe/Stage-2015/wiki/Routes#userresetpassword)
* [Confirm reset](https://github.com/Arvraepe/Stage-2015/wiki/Routes#userresetpasswordconfirm)
* [Invite collaborators](https://github.com/Arvraepe/Stage-2015/wiki/Routes#userinvitecoworkers)
* [Find like](https://github.com/Arvraepe/Stage-2015/wiki/Routes#userfindlike)

Every result has the same structure which looks like this:
```javascript
{ 
    "success" : boolean,  
    "messages" : [{
        "code" : String
        "message" : String
    },..]
    "data" : Object 
}  
```

# UserRoutes

The interface of our server userRoutes looks like this:
* /register - POST - expects 5 parameters: username, firstname, lastname, email, password
* /login - POST - expects 2 parameters: username and password
* /user/exists - GET - expects 1 parameter: username or email
* /user/updateuser - PUT - expects 3 parameters, and 2 more if user wants to also update password: firstname, lastname, email, oldPassword and newPassword.
* /user/uploadavatar - POST - expects a file, supported formats are: gif, png and jpg
* /user/resetpassword - POST - expects 1 parameter, email
* /user/resetpassword/confirm - PUT - expects 2 parameters, uuid and newPassword
* /user/invitecoworkers - POST - expects 1 parameter, an array of emails
* /user/findlike - GET - 1 parameter: username

## /register
This will register a new user. below is an example of request parameters. email and username needs to be unique so if it's already taken you will receive an error. In the response no data of the saved user is returned, you will only get a message and a success. You can also include a uuid, If you do the user will be added to the project which has a corresponding uuid when the registration is complete, see [Create project](https://github.com/Arvraepe/Stage-2015/wiki/Routes#projectcreate).
### Request params
```javascript
{
    email: "someone@gmail.com",
    firstname: "Glenn",
    lastname: "Van Looveren",
    password: "mypassword",
    username: "Glenn"
    projectId: "someProjectId"
}
```
### Response possible messages
```javascript
[
    { 
        code: "ERROR",
        message: "Username already exists."
    },
    {
        code: "ERROR",
        message: "A user has already registered using this email."
    },
    {
        code: "ERROR",
        message: "Provided email was incorrect." // can also be username, firstname, lastname etc...
    },
    {
        code: "WARN",
        message: "Project does not exist."
    {
        code: "INFO",
        message: "User registered successfully."
    }
]
```
### Response data
```javascript
{}
```

## /login
this checks the user credentials and returns a token. You need to use this token in future calls to the api. in the code below is an example of the request parameters and the data object returned by the api:
### Request params
```javascript
{
   username: "Glenn",
   password: "password"
}
```
### Response possible messages
```javascript
[
    {
        code: "ERROR",
        message: "username or password are incorrect."
    },
    {
        code: "INFO",
        message: "User logged in successfully."
    }
]
```
### Response data
```javascript
{
    token: "someTokenString",
    user: {
        email: "someone@gmail.com",
        firstname: "Glenn",
        lastname: "Van Looveren",
        imageUrl: "url to the default image",
        role: "user",
        username: "Glenn"
    }
}
```

## /user/exists
On user/exists we expect one parameter. if you want to check both you will need to make 2 different calls. The response data is pretty straight forward. if username and email is provided in the same request, the system will only check username.
### request data
```javascript
{
    email: "someone@gmail.com"
}
```
```javascript
{
    username: "Glenn"
}
```
### Response possible messages
```javascript
[
    {
        code: "INFO",
        message: "Fetched users"
    }
]
```
### response data
```javascript
{
    exists: false
}
```

## /user/updateuser
on updateUser you can change firstname, lastname and email as well as password. To change the user details you do not need to send a password. If you do send a password, you also need to send the old password. If the old password is not correct none of the other user data will be modified. You will also receive a message of this in the response. 
### Request params
```javascript
{
    email: "someone@gmail.com",
    firstname: "Glenn",
    lastname: "Van Looveren",
    newPassword: "myNewPassword",
    oldPassword: "myPassword"
    token: "someTokenString"
}
```
### Response prossible messages
```javascript
[
    {
        code: "ERROR",
        message: "A user has already registered using this email."
    },
    {
        code: "ERROR",
        message: "Provided email was incorrect." // can also be firstname, lastname etc...
    },
    {
        code: "ERROR",
        message: "Your password was incorrect, no changes have been made."
    },
    {
        code: "INFO",
        message: "User modified successfully."
    }
]
```
### Response data
```javascript
{
   user: {
        email: "someone@gmail.com",
        firstname: "Glenn",
        lastname: "Van Looveren",
        imageUrl: "url to the default image",
        role: "user",
        username: "Glenn"
    }
}
```

## /user/uploadavatar
When uploading an avatar the user will have to choose an image. The extension of this image will be saved in the database. If the user uploads more than one image the older image will be overwritten. Each user can only have one image. The image is renamed to the username of the user + the extension. Right now we only support GIF, JPG and PNG. The request will have to contain a file
### Request params
```javascript
{
    token: "sometokenstring"
}
```
### Response possible messages
```javascript
[
    {
        code: "ERROR",
        message: "File type was not supported."
    },
    {
        code: "INFO",
        message: "Avatar uploaded successfully."
    }
]
```
### Response data
```javascript
{
    imageUrl: "new url to image".
}
```

## /user/resetpassword
Reset password expects an email address, a domain and a recover path (recover path MUST end with a "/"). if the email has no registered user attached to it you will get an error message. if it does an email well be sent with the specified link. a uuid will be added to the link so you should handle this. You need this uuid in order to confirm the reset. There will be no data in the response.
### Request params
```javascript
{
    email: "someone@gmail.com",
    domain: "http://www.mydomain.com/",
    recoverPath: "path/to/recover/"
}
```
The user will receive an email which looks like this:
> _We've received a request to reset your collaboration account password._

> _To change your password, please click this link:_

> _http://www.mydomain.com/path/to/recover/d3ca87c0-f489-11e4-ae96-1305d5c9eeca_

> _Password reset links are valid for only 24 hours. If the link expires, you will need to submit a new request._

> _If you didn't request a change, please disregard this e-mail and your password will stay the same._

### Response possible messages
```javascript
[
    {
        code: "ERROR",
        message: "There is no user registered with that email."
    },
    {
        code: "INFO",
        message: "A mail has been sent to your email address."
    }
]
```
### Response data
```javascript
{}
```

## /user/resetpassword/confirm
In order to confrim the reset you will need the uuid. The server only requires the new password, so if you want the user to type the password twice you will need to provide that in the front end. The user can request the mail to be sent again but this will not make a new uuid. the uuid will remain valid for 24 hours. After this period the user will have to request a new password reset. if the user goes to the link with the provided uuid but it has already expired, the password will not be reset. The response data will be a user object. Same as in updateUser
### Request params
```javascript
{
    newPassword: "myNewPassword"
    uuid: "d3ca87c0-f489-11e4-ae96-1305d5c9eeca"
}
```
### Response possible messages
```javascript
[
    {
        code: "ERROR",
        message: "You clicked an invalid link."
    },
    {
        code: "ERROR"
        message: "The password provided is not valid."
    },
    {
        code: "INFO"
        message: "You can now log in using your new password."
    }
]
```
### Response data
```javascript
{
    user: {
        email: "someone@gmail.com",
        firstname: "Glenn",
        lastname: "Van Looveren",
        imageUrl: "url to the default image",
        role: "user",
        username: "Glenn"
    }
}
```
## /user/invitecoworkers
params should contain an array of emails. You should also send a domain and a registerPath. Like in resetpassword, the user will be sent an email with a specific link. 
### Request params
```javascript
{
    emails: [{
        email: "email1@gmail.com"
    },
    {
        email: "email2@gmail.com",
    },
    {
        email: "email3@gmail.com"
    },..],
    domain: "http://www.mydomain.com/",
    registerPath: "path/to/register/"
}
```
### Response possible messages
```javascript
[
    {
        code: "INFO",
        messages: "3 emails have been sent" //number is a variable, message will adapt when only 1 mail
    }
]
```
### response data
```javascript
{}
```
## /user/findlike

findlike expects atleast 3 characters, it will find all usernames that contains the specified username. results are sorted by how many times you are in a project with a user. If you are in 5 projects and there's someone with you who is also in those 5 projects and the string occurs in his username, he will be on top of the list. Only the top 10 results are returned. Requires a token. Note that if you delete a project you no longer have 5 projects in commen.
### Request params
```javascript
{
    token: "someTokenString",
    username: "gle"
}
```
### Response possible messages
```javascript
[
    {
        code: "ERROR",
        message: "Please query using more than 1 character."
    },
    {
        code: "INFO"
        message: "Users fetched succesfully."
    }
]
```
### Response data
```javascript
{
    users: [{
        email: "someone@gmail.com",
        firstname: "Glenn",
        lastname: "Van Looveren",
        imageUrl: "url to the default image",
        username: "Glenn"
        value: 5
    }, ..]
}
```
#ProjectRoutes

every route expects a JWT token.
* /project/create - POST - 6 parameters: code, name, description, collaborators, dealine and states
* /project/getprojects - GET - no parameters
* /project/getproject - GET - 1 parameter: projectId
* /project/delete - DELETE - 1 parameter: projectId
* /project/update - PUT - 5 parameters: name, description, colaborators, dealine and states
* /project/changeleader - PUT - 2 parameters: projectId, userId
* /project/membersdesc - GET - 1 parameter: projectId
* /project/members - GET - 1 parameter: projectId

## /project/create
create will make a new project. Name, code and description are required(note that code cannot be changed after the creation of the project). Collaborators is an array of strings, these strings can represent 2 things, a username or a password. If a username exists they will be added to the project. If not the system will make a warning message saying the user does not exist, the system will not abort the operation. if an email exists the user will be added to the project and won't receive any mail. If not, an email will be sent to the specified email address with a registrationlink. If the user uses this link to register, he will automatically be added to the project when the registration is complete. The leader of the project will always be the person that created it. Deadline and collaborators are optional. The server will sent back a data object with the created project in it.
### request params
```javascript
{
    code: "TEST",
    name: "My Project"
    description: "description of what my project is about"
    deadline: "2015-05-20T22:00:00.000Z" //this represents a Date Object
    collaborators: ["username", "someone@gmail.com", ..]
    standardStates: ["Not Started", "In Progress", "Done",..]
    token: "sometokenstring"
}
```
### Response possible messages
```javascript
[
    {
        code: "ERROR",
        message: "name needs to be between x and y characters long" //name can also be description, code etc... x and y will vary
    },
    {
        code: "WARN",
        message: "username does not exist"
    },
    {
        code: "WARN",
        message: "You cannot add yourself to a project you own."
    },
    {
        code: "INFO",
        message: "x emails have been sent" // message will adapt when there is only 1 email sent
    },
    {
        code: "INFO", 
        message:"Your project now has x collabortors" //message will adapt when there's only 1 collaborator
    }
]
```
### Response data 
```javascript
data : {
    project : {
    code: "TEST",
    collaborators: ["userId1", "userId2", ..],
    deadline: "2015-05-20T22:00:00.000Z", //this represents a Date Object
    description: "description of what my project is about",
    leader: "userId3",
    name: "My Project",
    standardStates: ["Not Started", "In Progress", "Done",..],
    startDate: "2015-05-12T22:00:00.000Z", //this represents a Date object,
    _id: "projectId1"
   }
}
```

## /project/getprojects
getProjects will fetch all the projects associated with the current user. The respone will contain 2 arrays, one will be all the projects in which the user is the leader, and the other where the user is a collaborator.
### Request parameters
```javascript 
{
    token: "sometokenstring"
}
```
### Response possible messages
```javascript
[
    {
        code: "INFO",
        messages: "Projects fetched."
    }
]
```
### Response data
```javascript
{
    myProjects: [{
        code: "TEST",
        collaborators: ["userId1", "userId2", ..],
        deadline: "2015-05-20T22:00:00.000Z", //this represents a Date Object
        description: "description of what my project is about",
        leader: "userId3",
        name: "My Project",
        standardStates: ["Not Started", "In Progress", "Done",..],
        startDate: "2015-05-12T22:00:00.000Z", //this represents a Date object,
        _id: "projectId1"
   }, ..],
   otherProjects: [{
        code: "PROJECT",
        collaborators: ["userId3", "userId2", ..],
        deadline: "2015-05-20T22:00:00.000Z", //this represents a Date Object
        description: "description of what my project is about",
        leader: "userId1",
        name: "Someone's Project",
        standardStates: ["Not Started", "In Progress", "Done",..],
        startDate: "2015-05-12T22:00:00.000Z", //this represents a Date object,
        _id: "projectId2"
    },..]
}
```
## /project/getproject
getproject will fetch a specefic project. The system will also fetch all user data in the project, so collaborators will be an array of user objects instead of just an array of userId strings. It will also get all the boards for the project. This will be an array. The board objects will have a special "statesMap" property. This is an array of objects. The key of each object is a state of the board. The number represents how many tasks are in that state. 
### Request params
```javascript
{
    projectId: "projectId1"
    token: "sometokenstring"
}
```
### Response possible messages
```javascript
[
    {
        code: "ERROR",
        message: "You have no rights to see this project."
    },
    {
        code: "INFO",
        message: "Project fetched successfully.'
    }
]
```
### Response data
```javascript
{
    project: {
        boards: [{ 
            name: "General",
            projectId: "projectId1",
            states: ["Not started", "In progress", "Done",..],
            statesMap: [{"Not Started": 0}, {"In progress": 0}, {"Done": 0},..],
            _id: "boardId"
        },..],
        code: "TEST",
        collaborators: [{
            imageUrl: "url to image",
            name: "Glenn Van Looveren",
            username: "Glenn",
            _id: "userId3"
        },..],
        deadline: "2015-05-20T22:00:00.000Z", //this represents a Date Object
        description: "description of what my project is about.",
        leader: {
            imageUrl: "url to image",
            name: "Sam Baeck",
            username: "Sam",
            _id: "userId2"
        },
        name: "My Project",
        standardStates: ["Not Started", "In Progress", "Done",..],
        startDate: "2015-05-12T22:00:00.000Z", //this represents a Date object,
        _id: "projectId2"
    }
}
```
## /project/delete
Will delete the specified project. You cannot delete projects you do not own. only requires a projectId
### Request params
```javascript
{
    projectId: "projectId4",
    token: "sometokenstring"
}
```
### Response prossible messages
```javascript
[
    {
        code: "ERROR",
        message: "You have no right to delete the project.",
    },
    {
        code: "INFO",
        message: "Project has been deleted."
    }
]
```
### Response data
```
{}
```

## /project/update
update works similar to create. it still expects a list of collaborators, so if you want to add just 1 collaborator you still need to make an update call with all previous collaborators in the array, in addition to the new collaborator. the same goes for states. The server will give a response of the updated project, however, unlike create, the project will now have all the users objects instead of just the userId strings.
### Request params
```javascript
{
    collaborators: ["aUsername", "anEmail@gmail.com",..],
    deadline: "2015-06-16T22:00:00.000Z", //this represents a date object
    description: "My new description.",
    name: "myNewProjectName",
    standardStates: ["todo", "started", "done",..],
    _id: "projectId4",
    token: "sometokenstring"
}
```
### Response possible messages
```javascript
[
    {
        code: "ERROR",
        message: "name needs to be between x and y characters long" //name can also be description, x and y will vary
    },
    {
        code: "ERROR",
        message: "You cannot update a project you do not own"
    },
    {
        code: "WARN",
        message: "username does not exist"
    },
    {
        code: "WARN",
        message: "You cannot add yourself to a project you own."
    },
    {
        code: "INFO",
        message: "x emails have been sent" // message will adapt when there is only 1 email sent
    },
    {
        code: "INFO", 
        message:"Your project now has x collabortors" //message will adapt when there's only 1 collaborator
    },
    {
        code: "INFO",
        message: "Project updated successfully."
    }
]
```
### Response data
```javascript
{
    project: {
        boards: [{
            name: "General",
            projectId: "projectId4",
            states: ["not started", "in progress", "done"],
            statesMap: [
                {
                    "not started": 0
                },
                {
                    "in progress": 0
                },
                {
                    "done": 0
                }
            ],
            _id: "boardId1"
        },..]
        code: "PROJ4"
        collaborators: [{
            imageUrl: "url to image",
            name: "Glenn Van Looveren",
            username: "GlennVL",
            _id: "userId1"
        },..],
        deadline: "2015-06-16T22:00:00.000Z", //this represents a date object
        description: "My new description.",
        leader: {
            imageUrl: "url to image",
            name: "Sam Baeck",
            username: "SamB",
            _id: "userId2"
        },
        name: "myNewProjectName",
        standardStates: ["todo", "started", "done",..],
        startDate: "2015-06-22T22:00:00.000Z", //this represents a date object
        _id: "projectId4"
    }
}
```

## /project/changeleader
changeleader will change the leader of the project to the specified user. Only the leader of the project can change the leader. Only collaborators of projects can become leaders.
### Request params
```javascript
{
    projectId: "projectId4",
    userId: "userId2",
    token: "sometokenstring"
}
```
### Response possible messages
```javascript
[
    {
        code: "ERROR",
        message: "You cannot promote someone to leader if you are not the leader"
    },
    {
        code: "INFO",
        message: "You are no longer leader of this project"
    }
]
```
### Response data
```javascript
{
    project: {
        boards: [{
            name: "General",
            projectId: "projectId4",
            states: ["not started", "in progress", "done"],
            statesMap: [
                {
                    "not started": 0
                },
                {
                    "in progress": 0
                },
                {
                    "done": 0
                }
            ],
            _id: "boardId1"
        },..]
        code: "PROJ4"
        collaborators: [{
            imageUrl: "url to image",
            name: "Sam Baeck",
            username: "SamB",
            _id: "userId2"
        },..],
        deadline: "2015-06-16T22:00:00.000Z", //this represents a date object
        description: "My new description.",
        leader: {
            imageUrl: "url to image",
            name: "Glenn Van Looveren",
            username: "GlennVL",
            _id: "userId1"
        },
        name: "myNewProjectName",
        standardStates: ["todo", "started", "done",..],
        startDate: "2015-06-22T22:00:00.000Z", //this represents a date object
        _id: "projectId4"
    }
}
```
# BoardRoutes

* /board/create - POST - 4 params: name, description, deadline(optional), states
* /board - GET - 1 param: boardId
* /board - PUT - 5 params: name, description, deadline, states, _id
* /board - DELETE - 1 param: boardId
* /boardsdescriptors - GET - 1 param: projectId

## /board/create
This will create a board in the project. Must be the leader of a project to be able to create a board.
### Request params
```javascript
{
    deadline: "2015-06-16T22:00:00.000Z", //this represents a date object
    description: "board description.",
    name: "board name",
    projectId: "projectId2",
    states: ["todo", "started", "done"],
    token: "sometokenstring"
}
```
### Response possible messages
```javascript
[
    {
        code: "ERROR",
        message: "You are not the leader of this project"
    },
    {
        code: "ERROR",
        message: "property is invalid" // any property of the board that is validated can produce this error, the name of the property will be in the message
    },
    {
        code: "INFO",
        message: "the <boardname> board has been created for your project"
    }
]
```
### Response data
```javascript
{
    board:
        description: "board description.",
        name: "board name",
        projectId: "projectId2",
        states: ["todo", "started", "done"],
        statesMap: [{
            "todo": 0
        },
        {
            "started": 0
        },
        {
            done: 0
        }],
        _id: "boardId5"
    }
}
```

## /board - GET
returns a board with the provided id. You need to be a member of the project to get a board.
### Request params
```javascript
{
    boardId: "boardId2",
    token: "sometokenstring"
}
```
### Response possible messages
```javascript

```
### Response data
```javascript
{
    board: {
        description: "My board description.",
        name: "my board",
        parentProject: {
            code: "PROJ8",
            collaborators: [{
                imageUrl: "url to image",
                name: "Glenn Van Looveren",
                username: "GlennVL",
                _id: "userId1"
            },..],
            leader: {
                imageUrl: "url to image",
                name: "Sam Baeck",
                username: "SamB",
                _id: "userId2"
            },
            name: "My project",
            startDate: "2015-06-22T22:00:00.000Z", //this represents a date object
            _id: "projectId8"
        },
        projectId: "projectId8",
        states: ["started", "done"],
        tasks: [{
            assignee: {
                firstname: "Glenn",
                lastname: "Van Looveren",
                imageUrl: "url to image",
                username: "GlennVL",
                _id: "userId1"
            },
            boardId: "boardId2",
            comments: [{
                comment: "nice work!",
                timestamp: "2015-06-22T22:00:00.000Z", //this represents a date object
                user: {
                    firstname: "Glenn",
                    lastname: "Van Looveren",
                    imageUrl: "url to image",
                    username: "GlennVL",
                    _id: "userId1"
                },
                _id: "commentId16"
            },..],
            creator: {
                firstname: "Glenn",
                lastname: "Van Looveren",
                imageUrl: "url to image",
                username: "GlennVL",
                _id: "userId1"
            },
            description: "board description",
            identifier: "PROJ8-1",
            important: false,
            projectId: "projectId8",
            state: "done",
            title: "task title",
            _id: "taskId8"
            }..],
        _id: "boardId2"
    }
}
```

## /board - PUT
update the specified board. only the project leader can update a board.
### Request params
```javascript
{
    description: "my new description",
    name: "newName",
    states: ["todo", "started" "done"],
    token: "sometokenstring",
    _id: "boardId8"
}
```
### response possible messages
```javascript
```
### response data
```javascript
{
    board: {
        description: "my new description",
        name: "newName",
        parentProject: {
            code: "PROJ7",
            collaborators: [{
                imageUrl: "url to image",
                name: "Glenn Van Looveren",
                username: "GlennVL",
                _id: "userId1"
            },..],
            leader: {
                imageUrl: "url to image",
                name: "Arne Van Raepenbusch",
                username: "ArneVR",
                _id: "userId3"
            },
            startDate: "2015-06-22T22:00:00.000Z", //this represents a date object
            _id: "projectId7"
        },
        projectId: "projectId7"
        states: ["todo", "started", "done"],
        tasks: [{
            assignee: {
                firstname: "Glenn",
                lastname: "Van Looveren",
                imageUrl: "url to image",
                username: "GlennVL",
                _id: "userId1"
            },
            boardId: "boardId8",
            comments: [{
                comment: "nice work!",
                timestamp: "2015-06-22T22:00:00.000Z", //this represents a date object
                user: {
                    firstname: "Glenn",
                    lastname: "Van Looveren",
                    imageUrl: "url to image",
                    username: "GlennVL",
                    _id: "userId1"
                },
                _id: "commentId16"
            },..],
            creator: {
                firstname: "Glenn",
                lastname: "Van Looveren",
                imageUrl: "url to image",
                username: "GlennVL",
                _id: "userId1"
            },
            description: "board description",
            identifier: "PROJ8-1",
            important: false,
            projectId: "projectId8",
            state: "done",
            title: "task title",
            _id: "taskId8"
        }..],
        _id: "boardId8"
    }
}
```
## /board - DELETE
Deletes a board, all tasks will also be deleted. Only leader can delete.
### request params
```javascript
{
    _id: "boardId5",
    token: "some token string"
}
```
### response possible messages
```javascript
{}
```
### Response data
```javascript
{}
```
## /boardsdescriptor
get all the boards for a specified project. Boards will not contain as much data compared to /board - GET.
### Request params
```javascript
{
    projectId: "projectId2",
    token: "sometokenstring"
}
### Request possible messages
```javascript
{}
```
### Response data
```javascript
{
    boards: [{
        name: "boardName",
        _id: "boardId5"
    },..]
}
```
# TaskRoutes

* /task/create - POST - 7 params: name, description, important, assignee, deadline, boardId, projectId
* /task - GET - 1 param: taskId
* /task - PUT - 6 params: name, description, important, assignee, deadline, state
* /task/comment - POST - 1 param: comment
* /task/comment - PUT - 2 params: comment, _id
* /task/comment - DELETE - 1 param: _id
* /task/switchboard - PUT - 2 params: _id, boardId
* /task/changestate - PUT - 2 params: state and _id

## /task/create
this will create a new task, every member of the project can create a new task.
### Request params
```javascript
{
    task: {
        assignee: "userId1",
        boardId: "boardId5",
        deadline: "2015-06-11T22:00:00.000Z",
        description: "a description of the task",
        important: true,
        projectId: "projectId5",
        title: "TaskTitle"
    },
    token: "sometokenstring"
]
```
### Response data
```javascript
{
    task: {
        assignee: {
            firstname: "Glenn",
            lastname: "Van Looveren",
            imageUrl: "url to image",
            username: "GlennVL",
            _id: "userId1"
        },
        boardId: "boardId5",
        comments: [],
        creator: {
            firstname: "Glenn",
            lastname: "Van Looveren",
            imageUrl: "url to image",
            username: "GlennVL",
            _id: "userId1"
        },
        deadline: "2015-06-11T22:00:00.000Z",
        description: "a description of the task",
        identifier: "PROJ5-5",
        important: true,
        projectId: "projectId5",
        state: "todo",
        title: "TaskTitle"
        _id: "taskId5"
    }
}
```

## /task - GET
gets the task with specified id. also retrieves the states of the board the task is in. 
### Request params
```javascript
{
    _id: "taskId5"
    token: "sometokenstring"
}
```
### Response data
```javascript
{
    boardstates: ["todo", "started", "done"],
    task: {
        assignee: {
            firstname: "Glenn",
            lastname: "Van Looveren",
            imageUrl: "url to image",
            username: "GlennVL",
            _id: "userId1"
        },
        boardId: "boardId5",
        comments: [{
            comment: "well done",
            user: {
                firstname: "Glenn",
                lastname: "Van Looveren",
                imageUrl: "url to image",
                username: "GlennVL",
                _id: "userId1"
             },
            _id: "commentId"
        },..],
        creator: {
            firstname: "Glenn",
            lastname: "Van Looveren",
            imageUrl: "url to image",
            username: "GlennVL",
            _id: "userId1"
        },
        deadline: "2015-06-11T22:00:00.000Z",
        description: "a description of the task",
        identifier: "PROJ5-5",
        important: true,
        projectId: "projectId5",
        state: "todo",
        title: "TaskTitle",
        _id: "taskId5"
    }
}
```
## /task - PUT
updates a task. only creator and assignee can update a task. This path can be used to change states.
### Request params
```javascript
{
    task: {
        assignee: "userId1",
        deadline: "2015-06-11T22:00:00.000Z",
        description: "a description of the task",
        important: true,
        state: "done",
        title: "TaskTitle",
        _id: "taskId8"
    },
    token: "sometokenstring"
]
```
### Response data
```javascript
{
    task: {
        assignee: {
            firstname: "Glenn",
            lastname: "Van Looveren",
            imageUrl: "url to image",
            username: "GlennVL",
            _id: "userId1"
        },
        boardId: "boardId5",
        comments: [{
            comment: "well done",
            user: {
                firstname: "Glenn",
                lastname: "Van Looveren",
                imageUrl: "url to image",
                username: "GlennVL",
                _id: "userId1"
             },
            _id: "commentId"
        },..],
        creator: {
            firstname: "Glenn",
            lastname: "Van Looveren",
            imageUrl: "url to image",
            username: "GlennVL",
            _id: "userId1"
        },
        deadline: "2015-06-11T22:00:00.000Z",
        description: "a description of the task",
        identifier: "PROJ5-5",
        important: true,
        projectId: "projectId5",
        state: "todo",
        title: "TaskTitle",
        _id: "taskId5"
    }
}
```

## /task/comment - POST
Adds a comment to the specified task. Any member of the project can add comments.
### Request params
```javascript
{
    comment: "my comment on the task",
    _id: "taskId8",
    token: "sometokenstring"
}
```
### Response data
```javascript
{
    comment: {
        comment: "my comment on the task",
        timeStamp: "2015-06-11T22:00:00.000Z",
        user: {
            firstname: "Glenn",
            lastname: "Van Looveren",
            imageUrl: "url to image",
            username: "GlennVL",
            _id: "userId1"
        }
        _id: "commentId1"
    }
}
```
## /task/comment - PUT
Edit a comment, only the person who made the comment can edit it.
### Request params
```javascript
{
    comment: {
        comment: "my comment on the task",
        _id: "commentId1"
    },
    token: "sometokenstring"
}
```
### Response data
```javascript
{
    comment: {
        comment: "my comment on the task",
        timeStamp: "2015-06-11T22:00:00.000Z",
        user: {
            firstname: "Glenn",
            lastname: "Van Looveren",
            imageUrl: "url to image",
            username: "GlennVL",
            _id: "userId1"
        }
        _id: "commentId1"
    }
}
```
##/task/comment - DELETE
Deletes a comment. Only the assignee and the creator of a comment can delete a comment.
### Request params
```javascript
{
    commentId: "commentId1",
    token: "sometokenstring"
}
```
### Response data
```
{}
```
## /task/switchboard
Switches a task to the designated board. 
### Request params
```javascript
{
    task: {
        boardId: "boardId4",
        _id: "taskId8"
    },
    token: "sometokenstring"
}
```
### Response data
```javascript
{}
```
## /task/changestate
This can also be done by using /task - PUT, however this will not check if the person making the call is assignee or creator of the task. Changestate can be used by any person who is in the project. 
### Request params
```javascript
{
    task: {
        state: "done",
        _id: "taskId5"
    },
    token: "sometokenstring"
}
```
### Response data
```javascript
{
    task: {
        assignee: {
            firstname: "Glenn",
            lastname: "Van Looveren",
            imageUrl: "url to image",
            username: "GlennVL",
            _id: "userId1"
        },
        boardId: "boardId5",
        comments: [{
            comment: "well done",
            user: {
                firstname: "Glenn",
                lastname: "Van Looveren",
                imageUrl: "url to image",
                username: "GlennVL",
                _id: "userId1"
             },
            _id: "commentId"
        },..],
        creator: {
            firstname: "Glenn",
            lastname: "Van Looveren",
            imageUrl: "url to image",
            username: "GlennVL",
            _id: "userId1"
        },
        deadline: "2015-06-11T22:00:00.000Z",
        description: "a description of the task",
        identifier: "PROJ5-5",
        important: true,
        projectId: "projectId5",
        state: "done",
        title: "TaskTitle",
        _id: "taskId5"
    }
}
```
# NotificationRoutes
Notifications are made by the system automaticly. Everytime someone edits a task, board or project a notification is generated. You can make calls to make notifications, you can only get them.

* /notification/user - GET - 2 params: limit and timestamp;
* /notification/board - GET - 1 param: boardId

## /notification/user
Gets all notification in all project in which the user is member or leader of. timeStamp is optional. If timestamp is not provided system will fetch the most recent notifications.
### Request params
```javascript
{
    timeStamp: "2015-06-11T22:00:00.000Z",
    limit: "5",
    token: "sometokenstring"
}
```
### Response data
```javascript
{
    notifications: [{
        description:  " has created the <strong>tasks</strong> board in the <strong>Agile collaboration Webapp</strong> project",
        subjectDescriptor: {
            projectId: "projectId9",
            user: {
                firstname: "Glenn",
                lastname: "Van Looveren",
                imageUrl: "url to image",
                username: "GlennVL",
                _id: "userId1"
            }
        },
        subjectType: "BOARD",
        timestamp: "2015-06-11T22:00:00.000Z",
        type: "CREATE",
        _id: "notificationId5"
    },..]
}
```

## /notification/board
Gets all notification in the specified board. limit is how much notifications the system will fetch
### Request params
```javascript
{
    timeStamp: "2015-06-11T22:00:00.000Z",
    limit: "5",
    token: "sometokenstring",
    boardId: "boardId5"
}
```
### Response data
```javascript
{
    notifications: [{
        description:  " has created the <strong>My task</strong>task on the <strong>MyBoard</strong> board in the <strong>Agile collaboration Webapp</strong> project",
        subjectDescriptor: {
            projectId: "projectId9",
            boardId: "boardId5",
            taskId: "taskId16",
            user: {
                firstname: "Glenn",
                lastname: "Van Looveren",
                imageUrl: "url to image",
                username: "GlennVL",
                _id: "userId1"
            }
        },
        subjectType: "TASK",
        timestamp: "2015-06-11T22:00:00.000Z",
        type: "CREATE",
        _id: "notificationId5"
    },..]
}
```