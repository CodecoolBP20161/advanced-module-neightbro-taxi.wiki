You can find the Backend on Heroku using the following addresses: 
- http://neighbro.herokuapp.com                                                                
- http://neighbro-dev.herokuapp.com

#UserController#

###`/registration`###
Got a JSON string with the user datas (name, email, password, passwordConfirm).

This will validate the given datas (email already in use, not matched password, too short/long pw, empty fields, email not valid format) and give back a JSON with the error details.

If all field is valid, then save the user into the database, and returns the saved user as JSON.

**Be careful!!** Use keys in JSON equals to the User entity field names, so the method can cast it to a user object.

###`/logged-in-user`###
Give back the JSON object of the logged in user.

_example:_
```
{
  "id": 4,
  "name": "Ádám Horváth",
  "email": "horada1991@gmail.com",
  "username": "horada1991@gmail.com",
  "password": "$2a$10$CtaoeWfa2lkZNq/o4EmC5uyGbzsmqrj9i8tZxhmCkRmNsmsWDo2gG",
  "passwordConfirm": null,
  "roles": [
    {
      "id": 3,
      "name": "USER"
    }
  ]
}
```

_**If there's no logged-in user the response is:**_
```
{
  "errorMessages": [
    "Nobody is logged in!"
  ],
  "infoMessages": [],
  "loggedInUser": {
    "id": null,
    "name": "anonymous",
    "email": "anonymous@anonymous.com",
    "username": null,
    "password": null,
    "passwordConfirm": null,
    "roles": null
  }
}
```

##PORT: 9000##

###`/user-login`###
(Spring Security Redirection Handled)

###`/login`###
(Spring Security Redirection NOT Handled. Use only without browsers!)

Got a JSON string with the user login datas:
 * username - in this case email, but the expected key name is username!!
 * password - didnt hashed one!

**method=POST**

Authorize the user and give back a message. There's three possible messages:
* If password or username is invalid:
```
{
  "errorMessages": [
    "Invalid username or password!"
  ],
  "infoMessages": [],
  "loggedInUser": {...}
}
```
* When a user is already logged in in this session:
```
{
  "errorMessages": [
    "A user is already logged-in in this session!"
  ],
  "infoMessages": [],
  "loggedInUser": {
    "id": 4,
    "name": "Ádám Horváth",
    "email": "horada1991@gmail.com",
    "username": "horada1991@gmail.com",
    "password": "$2a$10$CtaoeWfa2lkZNq/o4EmC5uyGbzsmqrj9i8tZxhmCkRmNsmsWDo2gG",
    "passwordConfirm": null,
    "roles": [
      {
        "id": 3,
        "name": "USER"
      }
    ]
  }
}
```

* If the login was successful:
```
{
  "errorMessages": [],
  "infoMessages": [
    "Successfully logged in!"
  ],
  "loggedInUser": {
    "id": 4,
    "name": "Ádám Horváth",
    "email": "horada1991@gmail.com",
    "username": "horada1991@gmail.com",
    "password": "$2a$10$CtaoeWfa2lkZNq/o4EmC5uyGbzsmqrj9i8tZxhmCkRmNsmsWDo2gG",
    "passwordConfirm": null,
    "roles": [
      {
        "id": 3,
        "name": "USER"
      }
    ]
  }
}
```

**method=GET**

* `` (null) - if you send a GET req instead of POST

_example:_
```
{
    "username": "user@email.com",
    "password": "password"
}
```

###`/logout`###
Logging out the currently logged in user.

Its not working with web frontend!

###`/user-logout`###
This is working with web frontend!

Response:
```
{
  "errorMessages": [],
  "infoMessages": [
    "You have been logged out successfully."
  ],
  "loggedInUser": {
    "id": null,
    "name": "anonymous",
    "email": "anonymous@anonymous.com",
    "username": null,
    "password": null,
    "passwordConfirm": null,
    "roles": null
  }
}
```




***
#Youe can use the following routes to make custom queries. (For admin roled users only):#
```
{
  "_links": {
    "users": {
      "href": "http://localhost:9000/users{?page,size,sort}",
      "templated": true
    },
    "userRoles": {
      "href": "http://localhost:9000/user-roles{?page,size,sort}",
      "templated": true
    },
    "profile": {
      "href": "http://localhost:9000/profile"
    }
  }
}
```