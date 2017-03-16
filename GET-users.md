# User Resource

    GET /users

## Description
This endpoint will return all of the users.

## Authentication
None

## Return Format
A list of `user` objects with the following keys and values:

- **`_id`** - User's unique object id
- **`username`** - String representation of the username
- **`first_name`** - String representation of the First name
- **`last_name`** - String representation of the Last name
- **`password`** - String representation of the Password
- **`email`** - String representation of the Email
- **`security`** - Security preferences object for the specific user.
- **`notification_preferences`** - Notification preferences object for the specific user
- **`notification_list`** - List of notification object id's
- **`social_media`** - List of social media objects
- **`last_user_interaction`** - Date/time of the last time the user has used Social Pulse
- **`signup_date`** - Date/time when the user created a Social Pulse account
- **`email_is_verified`** - Boolean value stating if the user's email is verified or not

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return (shortened for example purpose)

`GET {Base_URL}/users` will return:
``` json
{
  "users": [
      {
        "_id": "58c5f854bf97a2fa479f5daf",
        "username": "test.user.2",
        "first_name": "test.2",
        "last_name": "user.2",
        "password": "password123.2",
        "email": "test.user.2@gmail.com",
        "__v": 0,
        "security": {
          "verification_code": null,
          "backup_email": null,
          "two_factor_auth": false
        },
        "notification_preferences": {
          "backup_email_reminder": true,
          "password_reminder": true,
          "updates": true,
          "newsletter": true
        },
        "notification_list": [],
        "social_media": [],
        "last_user_interaction": "2017-03-13T01:39:32.319Z",
        "signup_date": "2017-03-13T01:39:32.319Z",
        "email_is_verified": false
      }, 
      ...
}
```
