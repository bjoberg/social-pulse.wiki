The Social Pulse API provides access to Social Pulse content. Version 1 of the API is limited to retrieving user content. The API is a REST API. Currently, return format for all endpoints is JSON.

# Basics
**Base_Url**: http://localhost:8000/api/v1
# Endpoints
## GET
### User Resources
* [`GET` /users](https://github.com/bjoberg/social-pulse/wiki/GET-users)
* [`GET` /user/:userId](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId)
* [`GET` /user/:userId/username](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__username)
* [`GET` /user/:userId/first_name](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__first_name)
* [`GET` /user/:userId/last_name](https://github.com/bjoberg/social-pulse/wiki/Get-user__:userId__last_name)
* [`GET` /user/:userId/password](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__password)
* [`GET` /user/:userId/email](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__email)
* [`GET` /user/:userId/email_is_verified](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__email_is_verified)
* [`GET` /user/:userId/signup_date](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__signup_date)
* [`GET` /user/:userId/last_user_interaction](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__last_user_interaction)
* [`GET` /user/:userId/social](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__social)
* [`GET` /user/:userId/notification_list](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__notification_list)
* [`GET` /user/:userId/notification_preferences](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__notification_preferences)
* [`GET` /user/:userId/security](https://github.com/bjoberg/social-pulse/wiki/GET-user__:userId__security)
### Notification Resources
## PUT
### User Resources
* [`PUT` /user/:userId/username](https://github.com/bjoberg/social-pulse/wiki/PUT-user_:userId_username)
* [`PUT` /user/:userId/first_name]()
* [`PUT` /user/:userId/last_name]()
* [`PUT` /user/:userId/password]()
* [`PUT` /user/:userId/email]()
* [`PUT` /user/:userId/email_is_verified]()
* [`PUT` /user/:userId/last_user_interaction]()
* `PUT` /user/:userId/social 
* `PUT` /user/:userId/notification_preferences
* `PUT` /user/:userId/security  
### Notification Resources
## POST
### User Resources
* [`POST` /user]()  
### Notification Resources
## DELETE
### User Resources
* [`DELETE` /user/:userId]()  
### Notification Resources