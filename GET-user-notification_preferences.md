# User Resource

    GET /user/:userId/notification_preferences

## Description
This endpoint will return the notification preferences of a user with an `_id` value equal to the `userId` parameter in the request.

## Authentication
None

## Return Format
The `notification_preferences` of a single `user` object with the following keys and values:

- **`_id`** - User's unique object id
- **`notification_preferences`** - Notification preferences object for the specific user

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return

`GET {Base_URL}/user/58c5f854bf97a2fa479f5daf/notification_preferences` will return:

``` json
{
  "user": {
    "_id": "58c5f854bf97a2fa479f5daf",
    "notification_preferences": {
      "backup_email_reminder": true,
      "password_reminder": true,
      "updates": true,
      "newsletter": true
    }
  }
}
```
