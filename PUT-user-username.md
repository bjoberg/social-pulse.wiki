# User Resource

    PUT /user/:userId/username

## Description
This endpoint will return update the username of a user with an `_id` value equal to the `userId` parameter in the request.

## Authentication
None

## Headers
* **Content-Type**: application/json

## Body

``` json
{
  "username": "<updated-username>"
}
```

## Return format

``` json
{
  "output": "Success! the username has been save with value { _id: 58c5f854bf97a2fa479f5daf, username: '<updated-username>' }"
}
```

## Errors
- **`500` Internal Server Error** — Something is broken within the server.
- **`404` Not Found** — Misspelled route

## Example
**Request**

    PUT {Base_URL}/user/58c5f854bf97a2fa479f5daf/username

**Header**

Content-Type: application/json

**Body**

``` json
{
  "username": "test"
}
```

**Return**
``` json
{
  "output": "Success! the username has been save with value { _id: 58c5f854bf97a2fa479f5daf, username: 'test' }"
}
```