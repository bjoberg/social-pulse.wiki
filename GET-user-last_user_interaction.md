# User Resource

    GET /user/:userId/last_user_interaction

## Description
This endpoint will return the last time a user interacted with Social Pulse who has an `_id` value equal to the `userId` parameter in the request.

## Authentication
None

## Return Format
The `last_user_interaction` of a single `user` object with the following keys and values:

- **`_id`** - User's unique object id
- **`last_user_interaction`** - Date/time of the last time the user has used Social Pulse

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return

`GET {Base_URL}/user/58c5f854bf97a2fa479f5daf/last_user_interaction` will return:

``` json
{
  "user": {
    "_id": "58c5f854bf97a2fa479f5daf",
    "last_user_interaction": "2017-03-13T01:39:32.319Z"
  }
}
```
