# User Resource

    GET /user/:userId/email

## Description
This endpoint will return the email of a user with an `_id` value equal to the `userId` parameter in the request.

## Authorization
None

## Return Format
The `email` of a single `user` object with the following keys and values:

- **`_id`** - User's unique object id
- **`email`** - String representation of the email

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return (shortened for example purpose)

`GET {Base_URL}/user/58c5f854bf97a2fa479f5daf/email` will return:

``` json
{
  "user": {
    "_id": "58c5f854bf97a2fa479f5daf",
    "email": "test.user.2@gmail.com",
  }
}
```
