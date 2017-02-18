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
  "id": "67543243-f8db-404a-a181-78c41b193612",
  "name": "namename2",
  "email": "valamiuser@email.com",
  "username": "valamiuser@email.com",
  "password": "$2a$10$44E0rrmKDtml6l1/ywsbde.utsccfzhpMPTGN344Ewa.6SYcxjhmS",
  "passwordConfirm": null,
  "roles": [
    {
      "id": "f25d438e-ed4e-11e6-bc64-92361f002671",
      "name": "user"
    }
  ]
}
```

##PORT: 9000##

###`/user-login`###
(available on login fix branch)

###`/login`###
(available on TAXI-8 branch)

Got a JSON string with the user login datas:
 * username - in this case email, but the expected key name is username!!
 * password - didnt hashed one!

**method=POST**

Authorize the user and give back a message. There's three possible messages:
* `` (null) - if password or username is invalid
* `Successfully logged in!` (- if the login was successful, then it redirects to the /welcome page with this message, but its irrelevant, cause you will get only the string)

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

Response:

`You have been logged out successfully.`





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