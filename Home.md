# Introducation 
You can use the REST API to store and retrieve carbon usage data. The API is already configured in a docker container. You only need to run the container and consume the endpoints.

# Database Schema

![ERD](https://github.com/ssahim/carbonusageproject/blob/main/erd.jpg)

# Resources
The base URL for the REST API is `http://localhost:8080/api/`. The API has the following endpoints:

* Note: All endpoints are protected and only authenticated users are allowed to access the endpoints. First, you need to create a `superuser` (see [Readme](https://github.com/ssahim/carbonusageproject)) and the superuser will be able to create other users. You need to log in via `token/` endpoint to get the access token. which will later be used to access other endpoints.

| Endpoint     | Method| Description |
| ----------- | ----------- |---------|
| token/      | POST| With the help of this endpoint you can log in with the users that are already created in the system. once you provide your `username` and `password` in a JSON format, you can send the data with `post` method. the API will respond with `refresh` and `access` tokens. use the access token to access other endpoints. once the access token is expired you can get another one with a refresh token.        |
| token/refresh/   | POST| Refresh endpoint accepts only post request. you can send your { "refresh":"refresh token"}  object to the endpoint. it will respond with a new access token.  if the refresh token is invalidated then you need to relogin.  | 
|usage/ | GET| is a get endpoint that will return a list of carbon usage objects. |
| usage/add/|POST| requires post method to add a new object of carbon usage data|
| usage/update/id/ | PUT| updates a specific record with put method.|
| usage/delete/id/ | DELETE| deletes a specific record with delete method. |
|usage/type/ | GET| returns a list of usageType objects. |
| usage/type/add/ | POST| add a new type with post method |
| usage/type/update/id/| PUT| updates a specific usageType record|
| usage/type/delete/id/| DELETE| deletes a specific usageType record|
| user/| GET | returns a list of user records. Only `superuser` can access this endpoint |
| user/add| POST| adds a user object with post method. Only `superuser` can access this endpoint |
| user/update/id/ |PUT|  update a specific user with put method. Only `superuser` can access this endpoint |
| user/delete/id/ |DELETE|  delete a specific user with delete method. Only `superuser` can access this endpoint |

# Authentication
* Django Rest Framework simple JWT token authentication enables users to access resources with tokens. Users need to login first and receive the refresh and access tokens to access the endpoints.
 * We can also login to django admin page via [http://localhost:8080/admin](http://localhost:8080/admin)

# Pagination
The API uses pagination with ten results per page. a link is generated to the next and previous pages. A total count of records is also shown on the page.
# Filtering and sorting
The `usage/` endpoint can also be sorted in ascending and descending order in the following way:
* `usage/?sort=asc` for ascending the usage_at the field.
* `usage/?sort=desc` for descending the usage_at the field.
* `usage/?startdate=date&enddate=date` used for filtering on the date field.

# Usage_type data is preloaded
I have created a JSON file `preloadUType.json` in the usage app. Within the file, we have five objects of usage_type entity. By building and running the docker container the JSON file is executed and the data is loaded to the entity.

