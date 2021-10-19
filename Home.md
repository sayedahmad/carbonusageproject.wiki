# Introducation 
You can use the REST API to store and retrieve carbon usage data. The API is already configured in a docker container. You only need to run the container and consume the endpoints.

# Resources
The base URL for the REST API is `http://localhost:8080/api/`. The API has the following endpoints:

* Note: All endpoints are protected and only authenticated users are allowed to access the endpoints. First, you need to create a `superuser` (see [Readme](https://github.com/ssahim/carbonusageproject)) and the superuser will be able to create other users. You need to log in via `token/` endpoint to get the access token. which will later be used to access other endpoints.

| Endpoint      | Description |
| ----------- | ----------- |
| token/      | With the help of this endpoint you can log in with the users that are already created in the system. once you provide your `username` and `password` in a JSON format, you can send the data with `post` method. the API will respond with `refresh` and `access` tokens. use the access token to access other endpoints. once the access token is expired you can get another one with a refresh token.        |
| token/refresh/   | Refresh endpoint accepts only post request. you can send your { "refresh":"refresh token"}  object to the endpoint. it will respond with a new access token.  if the refresh token is invalidated then you need to relogin.  | 
|usage/ | is a get endpoint that will return a list of carbon usage objects. |
| usage/add/| requires post method to add new object of carbon usage data|