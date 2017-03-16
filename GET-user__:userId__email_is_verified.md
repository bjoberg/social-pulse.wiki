# User Resource

    GET /user/:userId/email_is_verified

## Description
This endpoint will return the email verification of a user with an `_id` value equal to the `userId` parameter in the request.

## Authorization
None

## Return Format
The `email_is_verified` field of a single `user` object with the following keys and values:

- **`_id`** - User's unique object id
- **`email_is_verified`** - Boolean value stating if the user's email is verified or not

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return (shortened for example purpose)

`GET {Base_URL}/user/58c5f854bf97a2fa479f5daf/email_is_verified` will return:

``` json
{
  "user": {
    "_id": "58c5f854bf97a2fa479f5daf",
    "email_is_verified": false,
  }
}
```
