# User Resource

    GET /user/:userId/first_name

## Description
This endpoint will return the first name of a user with an `_id` value equal to the `userId` parameter in the request.

## Authorization
None

## Return Format
The 'first_name` of a single `user` object with the following keys and values:

- **`_id`** - User's unique object id
- **`first_name`** - String representation of the First name

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return (shortened for example purpose)

`GET {Base_URL}/user/58c5f854bf97a2fa479f5daf/first_name` will return:

``` json
{
  "user": {
    "_id": "58c5f854bf97a2fa479f5daf",
    "first_name": "test.2",
  }
}
```
