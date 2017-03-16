# User Resource

    GET /user/:userId/username

## Description
This endpoint will return the username of a user with an `_id` value equal to the `userId` parameter in the request.

## Authorization
None

## Return Format
The `username` of a single `user` object with the following keys and values:

- **`_id`** - User's unique object id
- **`username`** - String representation of the username

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return (shortened for example purpose)

`GET {Base_URL}/user/58c5f854bf97a2fa479f5daf/username` will return:

``` json
{
  "user": {
    "_id": "58c5f854bf97a2fa479f5daf",
    "username": "test.user.2"
  }
}
```
