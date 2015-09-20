One of the nice things about Oryx is the ability to quickly get started with a set of models, with common CRUD patterns surfaced via a REST API. By default a set of routes will be generated for every model. This can be controlled more granularly by [defining the routes to include](https://github.com/zackehh/oryx/wiki/Model-Definition#route-inclusion).

### Route Syntax

When defining routes on a model, there is a very simple syntax:

```javascript
/(GET|POST|PUT|DELETE|PATCH|HEAD|TRACE|OPTIONS) \/[a-z]*/i
```

If your custom routes do not have a key matching this syntax, they will be ignored. Examples of such syntax can be found below in the default routes.

### Predefined Routes

By default, the following routes are exposed on your models:

- [GET /](#get-)
- [POST /](#post-)
- [PUT /](#put-)
- [DELETE /](#delete-)
- [GET /count](#get-count)
- [GET /info](#get-info)
- [GET /distinct/:field](#get-distinctfield)
- [GET /:id](#get-id)
- [POST /:id](#post-id)
- [PUT /:id](#put-id)
- [DELETE /:id](#delete-id)

All query interactions with these APIs accept the same query definitions as [Waterline](https://github.com/balderdashy/waterline). Queries can be passed as query parameters using any of the following forms:

```bash
# simple queries
?limit=5

# multi params for lists of values
?select=firstName&select=lastName
?select[]=firstName&select[]=lastName

# JSON for complex query structures
?where={"firstName":"Steve"}
?where=%7BfirstName%3A%22Steve%22%7D

# 'where' clauses can be provided by non-special params
# but do not affect special flags in the query language

# { where: { firstName: "Steve" } }
?firstName=Steve

# { limit: 3, where: { firstName: "Steve" } }
?firstName=Steve&limit=3

# 'where' clauses are clever and merge themselves
# if there are other filters provided, as below

# { where: { firstName: "Steve", lastName: "Irwin" } }
?lastName=Irwin&where={"firstName":"Steve"}
```

##### GET /

The standard retrieve endpoint, accepting any of the [Waterline](https://github.com/balderdashy/waterline) query syntax. This API accepts a query definition as shown above. By default, this will return 10 instances of the current model (with no particular sorting).

```bash
# find the first 5 instances where firstName === Steve
curl -X GET 'http://localhost:3000/api/v1/user?limit=5&firstName=Steve'
```

##### POST /

The standard create endpoint, taking a request body and creating a new instance of the model. This is passed directly to Waterline, so the behaviour should be almost identical.

```bash
# create a new user with firstName === 'Steve' and lastName === 'Irwin'
curl -X POST "http://localhost:3000/api/v1/user" -d '{
    "firstName": "Steve",
    "lastName": "Irwin"
}'
```

##### PUT /

The standard update endpoint, taking a request body with a `doc` key to use to update against all matching instances. If the `doc` key is not provided, the request will return an error. Please note that the `doc` key cannot be passed as a query string parameter.

```bash
# update all 'Steve Irwin' users to be 'Bindi Irwin'
curl -X PUT 'http://localhost:3000/api/v1/user?firstName=Steve&lastName=Irwin' -d '{
    "firstName": "Bindi"
}'
```

##### DELETE /

The standard deletion endpoint; deletes all documents matching the given query constraints.

```bash
# delete the latest document against this model
curl -X DELETE "http://localhost:3000/api/v1/user?sort=createdAt&limit=1"
```

##### GET /count

A simple way to find a count of all model instances matching a specific query, without returning the documents. 

```bash
# count the number of users named 'Steve'
curl -X GET "http://localhost:3000/api/v1/user/count?firstName=Steve"
```

##### GET /info

A small API to return the metadata of the current model. This simply returns the name of the model alongside the schema specified for the model. Useful when building dynamic clients. This API accepts no query parameters.

```bash
# retrieve model info
curl -X GET "http://localhost:3000/api/v1/user/info"
```

##### GET /distinct/:field

Returns a distinct list of values for the given field. When writing queries, keep in mind that this is not  native, but rather a client-side aggregation.

```bash
# find all firstNames where lastName === 'Irwin'
curl -X GET "http://localhost:3000/api/v1/user/distinct/firstName?lastName=Irwin"
```

##### GET /:id

Returns the instance with the provided document id. This will return a 404 if there is no such instance. No query parameters are accepted on this API.

```bash
# find the document with a primary key of '1'
curl -X GET "http://localhost:3000/api/v1/user/1"
```

##### POST /:id

Analogous to `findOrCreate`, this API will either return the document with the provided primary key, or it will create a new document using the request body using the provided primary key. The response will always contain the new instance, even if it was the document just created.

```bash
# ensure a document exists with a primary key of '1'
curl -X POST "http://localhost:3000/api/v1/user/1" -d '{
    "firstName": "Steve",
    "lastName": "Irwin"
}'
```

##### PUT /:id

Simple update API, providing the ability to update an existing model instance via the request body. If the instance does not exist, a 404 will be returned.

```bash
# update the document with primary key `1` to have firstName === 'Bindi'
curl -X PUT "http://localhost:3000/api/v1/user/1" -d '{
    "firstName": "Bindi"
}'
```

##### DELETE /:id

Removes a document with the given primary key value. This will return a 404 if the document does not exist. 

```bash
# delete the document with primary key `1`
curl -X DELETE "http://localhost:3000/api/v1/user/1"
```

### Response Formats

In order to guarantee at least some form of schema in the response payloads here, all results will be wrapped in the following format:

```
{
  "success": true,
  "result": {

  }
}
```

The `success` field is a shorthand for `200 <= statusCode < 400`, so the user doesn't have to worry about checking all possible success codes. The result is simply the results of the API call, and should always be an object to allow for safe parsing. 

If you want to use this yourself in your own models, you can require `OryxResponse` and use it as follows:

```javascript
var OryxResponse = require('oryx').OryxResponse;

function (req, res){
  res
    .status(200)
    .json(new OryxResponse(200, { message: "Hello World!" })
    .end();
}
```

If the first argument `isNaN`, the `statusCode` will be set to 500. If the second parameter is a String, it'll be wrapped up in `{ message: <string> }` to allow for uniform parsing.