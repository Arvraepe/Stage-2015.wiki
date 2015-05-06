Every result has the same structure which looks like this:
```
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

## Register
This will register a new user. below is an example of request parameters. email and username needs to be unique so if it already taken you will receive an error. In the response no data of the saved user is returned, you will only get a message and a success.
```
{
    email: "someone@gmail.com",
    firstname: "Glenn",
    lastname: "Van Looveren",
    password: "mypassword",
    username: "Glenn"
}
```

## Login
this checks the user credentials and returns a token. You need to use this token in future calls to the api. in the code below is an example of the request parameters and the data object returned by the api:
### Request
```
{
   username: "Glenn",
   password: "password"
}
```
### Response data
```
{
    token: "someTokenString",
    user: {
        email: "someone@gmail.com",
        firstname: "Glenn",
        lastname: "Van Looveren:,
        imageUrl: "url to the default image",
        role: "user",
        username: "Glenn"
    }
}
```
On user/exists we expect one parameter. So don't do user/exists?username=username&email=email. This will only check username. if you want to check both you will need to make 2 different calls: user/exists?username=username and user/exists?email=email

When uploading an avatar the user will have to choose an image. The extension of this image will be saved in the database. If the user uploads more than one image the older image will be overwritten. Each user can only have one image. The image is renamed to the username of the user + the extension. Right now we only support GIF, JPG and PNG.

user/uploads will get the image and return it in a base64 string, for now. (We are looking inot serve static)

user/resetpassword will sent an email to the user. The system will generate a uuid and builds a link to where you can insert a new password. The user can request the mail to be sent again but this will not make a new uuid. the uuid will remain valid for 24 hours. After this period the user will have to request a new password reset. if the user goes to the link with the provided uuid but it has already expired, the password will not be reset.

findlike expects atleast 3 characters, it will find all usernames that contains the specified username. results are currently not sorted but this will be a feature that is added later. The filter will put users who you've collaborated with previously first. 

#ProjectRoutes

every route expects a JWT token.
* /project/create - POST - 5 parameters: name, description, collaborators, dealine and states
* /project/getprojects - GET - no parameters
* /project/getproject - GET - 1 parameter: projectId
* /project/delete - DELETE - 1 parameter: projectId
* /project/update - PUT - 5 parameters: name, description, colaborators, dealine and states
* /project/changeleader - PUT - 2 parameters: projectId, userId

create will make a new project. Name and description are required. Collaborators is an array of strings, these strings can represent 2 things, a username or a password. If a username exists they will be added to the project. If not the system will make a warning message saying the user does not exist, the system will not abort the operation. if an email exists the user will be added to the project and won't receive any mail. If not, an email will be sent to the specified email address with a registrationlink. If the user uses this link to register, he will automatically be added to the project when the registration is complete. The leader of the project will always be the person that created it. The server will sent back a data object with the created project in it.
```
data : {
    project : {Object}
}
```
the states parameter is an array of objects which looks like this:
```
states : [
    {
        state : String
    },...
]
```

getProjects will fetch all the projects associated with the current user. The data object sent by the server looks like this:
```
data : {
    myProjects : [{Object},..]
    otherProjects : [{Object},..]
}
```
myProjects are project which current user is leader of, otherProjects are projects which user is a collaborator.

getproject will fetch a specefic project. The system will also fetch all user data in the project, so collaborators will be an array of user objects instead of just an array of userId strings.

delete is obvious. Only the leader of a project can delete.

update works similar to create. it still expects a list of collaborators, so if you want to add just 1 collaborator you still need to make an update call with all previous collaborators in the array, in addition to the new collaborator. the same goes for states. The server will give a response of the updated project, however, unlike register, the project will now have all the users objects instead of just the userId strings.

changeleader will change the leader of the project to the specified user. Only the leader of the project can change the leader. Only collaborators of projects can become leaders.