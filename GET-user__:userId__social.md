# User Resource

    GET /user/:userId/social

## Description
This endpoint will return the linked social media of a user with an `_id` value equal to the `userId` parameter in the request.

## Authentication
None

## Return Format
The `social_media` of a single `user` object with the following keys and values:

- **`_id`** - User's unique object id
- **`social_media`** - List of social media objects

## Errors
- **`500` Internal Server Error** - Something is broken within the server.
- **`404` Not Found** - Misspelled route.

## Return

`GET {Base_URL}/user/58c5f854bf97a2fa479f5daf/social` will return:

``` json
{
  "user": {
    "_id": "58c5f854bf97a2fa479f5daf",
    "social_media": []
  }
}
```
