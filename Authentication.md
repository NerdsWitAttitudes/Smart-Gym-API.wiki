# User Authentication

## Sign up
Signing up is the feature that allow the user to create an user account on the SmartGym system. This is possible through the user POST endpoint as described in our [Apiary](http://docs.smartgym.apiary.io/#reference/users/manage-users/create-a-user) documentation. Naturally this endpoint is publicly accessible although the request does have to come from a client that's authenticated using OAuth. 

The code is to be found in the [user handler](https://github.com/NerdsWitAttitudes/Smart-Gym-API/blob/develop/smartgymapi/handlers/user.py) file. When attempting to create a new user the request body is [validated](https://github.com/NerdsWitAttitudes/Smart-Gym-API/blob/develop/smartgymapi/lib/validation/auth.py#L4-L11) based on a couple of things.

First of all we check if there's not an existing user with the same email address. We also check if the `password` and `password_confirm` field contain the same value. If this is the case then the password will be hashed using [bcrypt](https://en.wikipedia.org/wiki/Bcrypt).

We've chosen to implement bcrypt because it prevents bruteforcing. Other hashing algorithms such MD5 and SHA256 are very fast and, since user passwords are usually not ridiculously long, it's possible to try every possible combination in a very small amount of [time](https://codahale.com/how-to-safely-store-a-password/). Because of this reason bcrypt is usually the recommended choice although of course this always remains up for discussion.

So the password gets hashed using bcrypt and the salt gets stored together with the user. Note that because we hash the password we ourselves are also unable to "decrypt" the password, nor should we want to.

```
def hash_password(password):
    salt = bcrypt.gensalt()
    return (bcrypt.hashpw(password.encode('utf-8'), salt).decode('utf-8'),
            salt.decode('utf-8'))
```

When this is done the request goes through the same process as if you were to update a user. The requests body gets [validated](https://github.com/NerdsWitAttitudes/Smart-Gym-API/blob/develop/smartgymapi/lib/validation/user.py) to see if we have everything and if the values are what we expect. If this is correct the values get appended to the new user and the user is persisted.
 

## Log in
Logging in is the process of allowing the user to authenticate him or herself within the system. This happens based on an email address and password that the user previously set when creating their account.

The endpoint is described in our [Apiary](http://docs.smartgym.apiary.io/#reference/authentication/login-a-user/login) documentation.

When the request comes in we first check if the request body does indeed contain an email address and password. If this is the case we will attempt to find the user using said email address. When the user is indeed found we hash the given password and see if it matches the hashed password stored for the user. If this is the case the user's session is started and the request handler will return a cookie the user can use to authenticate him or herself. See the [relevant code](https://github.com/NerdsWitAttitudes/Smart-Gym-API/blob/develop/smartgymapi/handlers/auth.py#L26-L56) for more information.

