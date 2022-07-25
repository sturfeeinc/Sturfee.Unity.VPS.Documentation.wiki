_class in Sturfee.DigitalTwin.Auth_

## Description

Provides functionalities to authorize an user. Manages authentication throughout the lifetime of app session

## Public Methods

Method | Description
------------ | -------------
[StartLoginFlow](#StartLoginFlow) | Authorizes a user based on username and password. 
[TryLogin](#TryLogin) | Tries to login the user based on the login inforation stored in cache
[LoginAsGuest](#LoginAsGuest) | Logs user as a guest user

## Properties
Name | Description
-----|-----
[SessionId](#SessionId) | Gets current authenticated session Id
[AuthToken](#AuthToken) | Gets current authentication token
[CurrentUser](#CurrentUser) | Gets the current logged in user

<br><br>

---
### StartLoginFlow

`StartLoginFlow(string username, string password, string code)`

#### Description

Authorizes a user based on username and password. Optionally, if you have an authorization code for a user you can use that code instead of username and password. If the user is successfuly logged in, the login information is saved in local cache
<br>

---
### TryLogin

`TryLogin()`

#### Description
Tries to login the user based on the login inforation stored in cache
<br>

---
### LoginAsGuest

`LoginAsGuest()`

#### Description
Logs user as a guest user
<br>

---
<br><br>

### SessionId

`SessionId`

#### Description
Gets current authenticated session Id<br>

---
### AuthToken

`AuthToken`

#### Description
Gets current A\authentication token
<br>

---
### CurrentUser

`CurrentUser`

#### Description
Gets the current logged in user
<br>
