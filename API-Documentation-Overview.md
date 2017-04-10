The Social Pulse API provides access to Social Pulse content. Version 1 of the API is limited to retrieving user content. The API is a REST API. Currently, return format for all endpoints is JSON.

# Basics
**Base_Url**: http://localhost:8000/api/v1
# Endpoints
## GET
* [`GET` /users](https://github.com/bjoberg/social-pulse/wiki/GET-users)
* [`GET` /user/:userId](https://github.com/bjoberg/social-pulse/wiki/GET-user)
* [`GET` /user/:userId/username](https://github.com/bjoberg/social-pulse/wiki/GET-user-username)
* [`GET` /user/:userId/first_name](https://github.com/bjoberg/social-pulse/wiki/GET-user-first_name)
* [`GET` /user/:userId/last_name](https://github.com/bjoberg/social-pulse/wiki/Get-user-last_name)
* [`GET` /user/:userId/password](https://github.com/bjoberg/social-pulse/wiki/GET-user-password)
* [`GET` /user/:userId/email](https://github.com/bjoberg/social-pulse/wiki/GET-user-email)
* [`GET` /user/:userId/email_is_verified](https://github.com/bjoberg/social-pulse/wiki/GET-user-email_is_verified)
* [`GET` /user/:userId/signup_date](https://github.com/bjoberg/social-pulse/wiki/GET-user-signup_date)
* [`GET` /user/:userId/last_user_interaction](https://github.com/bjoberg/social-pulse/wiki/GET-user-last_user_interaction)
* [`GET` /user/:userId/social](https://github.com/bjoberg/social-pulse/wiki/GET-user-social)
* [`GET` /user/:userId/notification_list](https://github.com/bjoberg/social-pulse/wiki/GET-user-notification_list)
* [`GET` /user/:userId/notification_preferences](https://github.com/bjoberg/social-pulse/wiki/GET-user-notification_preferences)
* [`GET` /user/:userId/security](https://github.com/bjoberg/social-pulse/wiki/GET-user-security)
## PUT
* [`PUT` /user/:userId/username](https://github.com/bjoberg/social-pulse/wiki/PUT-user-username)
* [`PUT` /user/:userId/first_name]()
* [`PUT` /user/:userId/last_name]()
* [`PUT` /user/:userId/password]()
* [`PUT` /user/:userId/email]()
* [`PUT` /user/:userId/email_is_verified]()
* [`PUT` /user/:userId/last_user_interaction]()
* `PUT` /user/:userId/social 
* `PUT` /user/:userId/notification_preferences
* `PUT` /user/:userId/security  
## POST
* [`POST` /user]()  
## DELETE
* [`DELETE` /user/:userId]()  