# User Resource

    GET /user/:userId/security

## Description
This endpoint will return the security preferences of a user with an `_id` value equal to the `userId` parameter in the request.

## Authentication
None

## Return Format
The `security` of a single `user` object with the following keys and values:

- **`_id`** - User's unique object id
- **`security`** - Security preferences object for the specific user.

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return

`GET {Base_URL}/user/58c5f854bf97a2fa479f5daf/security` will return:

``` json
{
  "user": {
    "_id": "58c5f854bf97a2fa479f5daf",
    "security": {
      "verification_code": null,
      "backup_email": null,
      "two_factor_auth": false
    }
  }
}
```
