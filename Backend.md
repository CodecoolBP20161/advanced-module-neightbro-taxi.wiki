#UserController#

###/registration###
Got a JSON string with the user datas (name, email, password, passwordConfirm).

This will validate the given datas (email already in use, not matched password, too short/long pw, empty fields) and give back a JSON with the error details.

**Be careful!!** Use keys in JSON equals to the User entity field names, so the method can cast it to a user object.




***
**See more routes at localhost:9000 after the app starts.**