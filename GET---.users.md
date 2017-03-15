# User Resource

    GET /users

## Description
This endpoint will return all of the users in the `user` database

## Authorization
None

## Return Format
A list of `user` objects with the following keys and values:

- **`_id`** - Users unique object id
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
- **`email_is_verified`** - Boolean value stating if the email is verified or not

## Errors
- **`500` Internal Server Error** — Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return (shortened for example purpose)

