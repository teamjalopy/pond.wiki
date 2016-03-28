## Rationale

Checking a request's authorisation (and, accordingly, the end-user's authorisation to perform protected acts and access protected information) is a matter of reading the request's `Authorization` header, which follows the form
```
Authorization: Bearer xxxx.yyyy.zzzz
```
Where the text following `Bearer` is what's known as a [JSON Web Token](https://jwt.io). Instead of performing old-fashioned session management through PHP by providing and receiving a PHP Session ID through the cookies interface, JWT is an authorisation strategy prime for a one-page app like ours.

The front end acquires the JWT by sending a username and password to the `/api/auth` endpoint, and it will receive a `401 Unauthorized` status if they fail, and a `200 OK` along with the Token if they succeed.

In order to demonstrate authorisation on future requests, the front end shall retain the JWT (usually in cookies or local storage) and send it in the `Authorization` header in all forthcoming requests.

Back end routes _could_ parse the header, verify token claims, and check the token's cryptographic signature every time they wanted to confirm authorisation, but that would be difficult and not concise.

## Code

Instead, the `Auth` class has a function which can be directly passed the Slim PSR-7 `Request` object, and will parse its headers internally. If you had a fictitious `/api/secret` route that you wanted to secure, you would use the following code:

```php
$app->get('/api/secret', function ($req, $res) {
    $auth = new \Pond\Auth($this); // the Auth object, passed the Slim dependency container
    $isAuth = $auth->isRequestAuthorized($req); // check if the request is authorized (regardless of user)
    if(!$isAuth) {
        $res->withStatus(401); // Unauthorized
    }
});
```

If you were trying to protect a user-specific action or resource, you would start your route with this `Auth` boilerplate:

```php
$app->get('/api/secret/{user_id}', function ($req, $res) {
    $auth = new \Pond\Auth($this); // the Auth object, passed the Slim dependency container
    $uid = $req->getAttribute('user_id'); // get the current user's ID
    $isAuth = $auth->isRequestAuthorized($req,$uid); // check if the request is authorized for *this user*
    if(!$isAuth) {
        $res->withStatus(401); // Unauthorized
    }
});
```

## Nota bene

In most cases, you will/should be checking _user-specific_ token authorisation. Sometimes token validation/verification processes may encounter a failing edge case, and `Auth` will behave as though it's unauthorised when it is. To debug this unusual behaviour, you should inspect the Apache/PHP error logs (typically, `/var/log/apache2/error.log`) as well as the Slim Monolog log file (`./logs/app.log` in the project directory). Reasons for validation failures should be verbose and well-documented.