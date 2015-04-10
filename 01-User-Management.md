Our collaboration tool will have **users** and we will need to have a way to manage them. Everyone will be able to **register** for an account. They will need to provide an _email_ (for resetting password), _username_, and a _password_. Once registered, the user is able to **login** (no need for email validation for now). When logged in the User should she a **dashboard** page with entry points to different functionalities (that will be added in future milestones). 

There should be an **avatar** on the dashboard indicating the logged-in user, from there the user should be able to access their settings. The user is allowed to change their _email_, _password_, and _avatar_ (file upload), but will need to enter his **password** to do so.

Users that have forgotten their password, should be able to **reset** them. They will receive an email with a link where they can change it.

User

A user schema looks like this:

* email String - Regex = ^[a-zA-Z0-9.!#$%&’*+/=?^_`{|}~-]+@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]+)*$
* username String - Has to be unique
* password - String Regex = ^[a-zA-Z]\w{7,20}$
* avatar
* firstName - String Regex = ^[a-z ,.'-]+$ (atleast 2 characters) 
* lastName - String Regex = ^[a-z ,.'-]+$ (atleast 2 characters) 
* salt 
* _id (db generated)
* __v (db generated)
* imageExtension - String, optional, only available when the user uploaded an avatar. 
* recovery : { //childDocument, optional, is generated when the user asks for a password reset.
    * uuid - String Unique
    * date - Date, when the recovery will expire
}



