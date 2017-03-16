# User Resource

    GET /user/:userId/signup_date

## Description
This endpoint will return the signup date of a user with an `_id` value equal to the `userId` parameter in the request.

## Authorization
None

## Return Format
The `signup_date` of a single `user` object with the following keys and values:

- **`_id`** - User's unique object id
- **`signup_date`** - Date/time when the user created a Social Pulse account

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return (shortened for example purpose)

`GET {Base_URL}/user/58c5f854bf97a2fa479f5daf/signup_date` will return:

``` json
{
  "user": {
    "_id": "58c5f854bf97a2fa479f5daf",
    "signup_date": "2017-03-13T01:39:32.319Z"
  }
}
```
