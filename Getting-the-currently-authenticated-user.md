In session-based PHP authentication, it's easy enough (if not securely) to retrieve the current user. You can set a `$_SESSION` key with the current user ID or username.

However, in this project, we'll be using JWT authentication, which is stateless, so there's no cookie that automatically contains the user ID. Nonetheless, it is possible to get the current user ID. It's wrapped inside the JWT!

I've added a new function that not only validates the JWT to make sure it's not fake, but extracts the embedded `uid` claim and returns it as an `int`.

**Nota bene:** This function returns a `RuntimeException` if there is, in fact, no current user logged in. But you don't have to check `isRequestAuthorized` beforehand; instead, just catch this exception so that you can handle the unauthorized request case in less code.

```php
try {
    $uid = $this->auth->getAuthorizedUserID($req);
} catch(RuntimeException $e) {
        return $res->withStatus(401);
}
```