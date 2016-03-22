In order to make response data more useful to the front end, all response data should be "wrapped" when sent to the client. The `StatusContainer` class makes this very easy. Let's consider an imaginary endpoint `GET /api/users` that retrieves a list of all users. Originally, the code would look like this:

```php
$app->get('/api/users', function($req, $res, $args) {
    $users = \Pond\User::all();
    return $res->withJson($users);
});
```

In the above code, we retrieve a `Collection` of `User` models using Eloquent, and with Slim, we use the `\Slim\Http\Response::withJson` convenience function to mutate the `Response` with a `Content-type` for JSON and to encode the provided object. The response body will look like this:

```json
[
    {
        "user_id": 1,
        "username": "test",
        "name": "TestUser",
        "type": "TEACHER",
        "password": "********",
        "salt": "peanut",
        "created_at": "2016-01-01",
        "updated_at": "2016-03-20"
    }
]
```

Aside from this result body, the only way that the client can determine the status or result of this request is the HTTP code, in this case, `200 OK`. That only provides a minimal amount of status metadata. With the `StatusContainer`, we provide richer status metadata within the response body. The `StatusContainer` consists of the following properties:

* status: _string_ - either 'success' or 'error'.
* type: _string?_ - only present in the 'error' state. Should resemble an exception type name for computer-readable error types.
* message: _string_ - may be empty. A human-readable status/action descriptor.
* data: _mixed_ - usually an object or array. The data of the response that has been wrapped.

The code to wrap the API data in the `StatusContainer` object is painfully simple. See below, the modified `GET /api/users` endpoint:

```php
$app->get('/api/users', function($req, $res, $args) {
    $users = \Pond\User::all();
    $stat = new \Pond\StatusContainer($users);
    $stat->message("Here are all the users");
    return $res->withJson($stat);
});
```

With those two additional lines of code, the response now looks like this:

```json
{
    "status": "success",
    "data": [
        {
            "user_id": 1,
            "username": "test",
            "name": "TestUser",
            "type": "TEACHER",
            "password": "********",
            "salt": "peanut",
            "created_at": "2016-01-01",
            "updated_at": "2016-03-20"
        }
    ],
    "message": "Here are all the users"
}
```