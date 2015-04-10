# UserRoutes

The interface of our server userRoutes looks like this:
* /register - POST - expects 5 parameters: username, firstname, lastname, email, password
* /login - POST - expects 2 parameters: username and password
* /user/exists - GET - expects 1 parameter: username or email
* /user/updateuser - PUT - expects 3 parameters, and 2 more if user wants to also update password: firstname, lastname, email, oldPassword and newPassword.
* /user/uploadavatar - POST - expects a file, supported formats are: gif
* /user/uploads/:username - GET - expects 1 parameter, username
* /user/resetpassword - POST - expects 1 parameter, email
* /user/resetpassword/confirm - PUT - expects 2 parameters, uuid and newPassword
* /user/invitecoworkers - POST - expects 1 parameter, an array of emails

Every result has the same structure which looks like this:
```
{ 
    "success" : boolean,`  
    "messages" : [{`  
        "code" : String`  
        "message" : String`  
    }]`  
    "data" : Object 
}  
```

Most of the paths defined are obvious and need no further explanation. 
On register, email and username needs to be unique.
On user/exists we expect one parameter. So don't do user/exists?username=username&email=email. This will only check username. if you want to check both you will need to make 2 different calls: user/exists?username=username and user/exists?email=email

When uploading an avatar the user will have to choose an image. The extension of this image will be saved in the database. If the user uploads more than one image the older image will be overwritten. Each user can only have one image. The image is renamed to the username of the user + the extension. Right now we only support GIF, JPG and PNG.

user/uploads will get the image and return it in a base64 string, for now. (We are looking inot serve static)

user/resetpassword will sent an email to the user. The system will generate a uuid and builds a link to where you can insert a new password. The user can request the mail to be sent again but this will not make a new uuid. the uuid will remain valid for 24 hours. After this period the user will have to request a new password reset. if the user goes to the link with the provided uuid but it has already expired, the password will not be reset.
