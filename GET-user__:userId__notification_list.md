# User Resource

    GET /user/:userId/notification_list

## Description
This endpoint will return the list of notification id's for a user with an `_id` value equal to the `userId` parameter in the request.

## Authentication
None

## Return Format
The `notification_list` of a single `user` object with the following keys and values:

- **`_id`** - User's unique object id
- **`notification_list`** - List of notification object id's

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return

`GET {Base_URL}/user/58c5f854bf97a2fa479f5daf/notification_list` will return:

``` json
{
  "user": {
    "_id": "58c5f854bf97a2fa479f5daf",
    "notification_list": []
  }
}
```
