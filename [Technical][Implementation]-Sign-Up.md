# Sign Up using OAuth2  
Sign up using OAuth2 providers like `google, facebook or github` will create a user with `username` same as `email` and a randomly generated password string.  
Later user can change the password.

# Sign Up manual  
User follows following steps to manually sign-up:
  * Enter `email` and clicks `next`
  * Client verifies whether email already in use. If in use, notify user of the error and ask to re-enter valid email.
  * If email is valid, then user enters the `password`.
  * With proper password checks, an entry for that user is saved in the db, with active status set to false, along with an OTP is sent to user's email.
  * User is asked to enter the OTP
  * User enters the OTP, client validates it and after successful validation user is redirected to `X` page.
## Endpoints
### To check if email already in use
Hit a POST request at endpoint `/user/exists/` with following data:
```
{
  "email": "<email>"
}
```
**If user exists**, response 200:  
```
{
  "exists": true
}
```
**If user doesn't exist**, response 404:
```
{
  "detail": "No User Found"
}
```
> **NOTE:** Throttling is applied on this endpoint so that it is not misused.

**If throttling limit is exceeded**, response 429:
```
{
  "detail": "Request was throttled. Expected available in 85730 seconds."
}
```
### To set the password and to send the OTP is password is good
Hit a POST request at endpoint **/user/sign-up/** with following data:
```
{
  "clientId": "<clientId>",
  "email": "<email>",
  "password": "<password>"
}
```
**If anything wrong with any field**, response 400:
```
{
  "<fieldName1>": [
      "error1",
      "error2"
  ],
  "<fieldName2>": [
      ........
  ]
}
```
**If user already exists**, response 400:
```
{
  "email": [
      "User with this email already exists!"
  ]
}
```
**If everything good**, response 200:
```
{
  "message": "OTP Sent Successfully."
}
```
### To validate OTP
Hit with a POST request at `/user/verify-otp/` with following data:
```
{
  "email": "<email>",
  "otp": "<otp>",
  "clientId": "<clientId>",
  "context": "SIGN_UP"
}
```
**If everything works**, response 200:
```
{
    "accessToken": "<access token>",
    "expiresIn": 36000,
    "tokenType": "Bearer",
    "scope": "read write",
    "refreshToken": "<refresh token>"
}
```