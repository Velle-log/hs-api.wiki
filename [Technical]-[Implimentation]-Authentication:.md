## Instructions to Login/Signup a user with google-oauth2:
**Request:**  
Send a **POST** request to endpoint **http://api.something.fk/auth/convert-token/** with following body:  
```
{
    "grant_type": "convert_token",
    "client_id": "client id of the application (created in admin panel)",
    "backend": "google-oauth2",
    "token": "token returned by authorization server"
}
```  
**Response:**  
```
{
    "access_token": "access token of the api",
    "expires_in": 36000,
    "token_type": "Bearer",
    "scope": "read write",
    "refresh_token": "refresh token of the api"
}
```  
**Further requests:** All the requests that require authorization must include following **header** (without quotes) -  
```
Authorization: "Bearer access_token"
```  
--------------------------------------------------------------------------------------------------------------  
## Instructions to revoke the tokens (Log a user out):  
**Request:**  
Send a **POST** request to endpoint **http://api.something.fk/auth/revoke-token/** with following body:
```
{
  "client_id":"client id of the application (created in admin panel)",
  "token":"access_token"
}
```  
**Note:** Don't forget to include **Authorization** header in this request.