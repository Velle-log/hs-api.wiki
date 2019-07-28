## Local API Instructions:  
Declare following two environment variables to enable **_google-oauth2_** before running the API:  
```
HS_GOOGLE_OAUTH2_KEY='<google-oauth2_key>'
HS_GOOGLE_OAUTH2_SECRET='<google-oauth2_secret>'
```

Declare following two environment variables to enable **_facebook oauth2_** before running the API:  
```
HS_FB_OAUTH2_KEY='<fb-app-id>'
HS_FB_OAUTH2_SECRET='<fb-app-secret>'
```  
Declare following two environment variables to enable **_GitHub oauth2_** before running the API:  
```
HS_GITHUB_OAUTH2_KEY='<github-client-key>'
HS_GITHUB_OAUTH2_SECRET='<github-client-secret>'
```

## Apps OAuth Flow
**GitHub**:  
[Flow Docs](https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/#non-web-application-flow)  
[Generate Dev Token](https://github.com/settings/tokens)  

## Instructions to Login/Signup a user with social-auth:
**Request:**  
Send a **POST** request to endpoint **http://api.something.fk/auth/convert-token/** with following body:  
```
{
    "grantType": "convert_token",
    "clientId": "<client id of the application (created in admin panel)>",
    "backend": "google-oauth2" for Google or "facebook" for Facebook or "github" for GitHub,
    "token": "<token returned by authorization server>"
}
```  
**Response:**  
```
{
    "accessToken": "<access token of the api>",
    "expiresIn": 36000,
    "tokenType": "Bearer",
    "scope": "read write",
    "refreshToken": "<refresh token of the api>"
}
```  
**Further requests:** All the requests that require authorization must include following **header** (without quotes) -  
```
Authorization: "Bearer <access_token>"
```  

## Instructions to login using username/password based authentication:
**Request**:
Send a **POST** request to the endpoint `https://api.something.fk/auth/token/` with following body:
```
{
    grant_type: "password",
    username: "<username>",
    password: "<password>",
    clientId: "<clientId>"
}
```
**Response**:
```
{
    "accessToken": "<access token of the api>",
    "expiresIn": 36000,
    "tokenType": "Bearer",
    "scope": "read write",
    "refreshToken": "<refresh token of the api>"
}
```

Similarly, token can be refreshed using the same endpoint above with the following request body:  
**Request**:
```
{
    "token": "<refresh_token>",
    "grant_type": "refresh_token",
    "clientId": "<clientId>"
}
```
**Response**:
```
{
    "accessToken": "<access token of the api>",
    "expiresIn": 36000,
    "tokenType": "Bearer",
    "scope": "read write",
    "refreshToken": "<refresh token of the api>"
}
```
--------------------------------------------------------------------------------------------------------------  
## Instructions to revoke the tokens (Log a user out):  
**Request:**  
Send a **POST** request to endpoint **http://api.something.fk/auth/revoke-token/** with following body:
```
{
  "clientId":"<client id of the application (created in admin panel)>",
  "token":"<access_token>"
}
```  

## Getting current logged in user:
**Request:** Just sent a get request with token in `Authorization` header.  
**Response:**
```
{
  "username": "<username>",
  "email": "<email>",
  "firstName": "<first name>",
  "lastName": "<last name>"
}
```
**Note:** Don't forget to include **Authorization** header in this request.