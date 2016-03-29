Imagine you have a form that you want to submit as a part of your request. This is a minimal example:
```html
<form ng-submit="submitLogin()">
    <input type="text" ng-model="loginUsername">
    <input type="password" ng-model="loginPassword">
    <button>Log in</button>
</form>
```
Assuming some ancestor of this form, including the `body` or the `form` itself, is labelled `ng-controller="yourControllerName"` (or your routes define a controller for this view), then the corresponding controller script will look like this.

```js
$scope.submitLogin = function() {

    $scope.errors = []
    
    // build an object with the form data (note the reference of Angular model names defined in the HTML)
    var loginData = { 'username' : $scope.loginUsername, 'password' : $scope.loginPassword };

    // you can print this object to the browser console for debug purposes (very helpful)  
    console.log(loginData);
    
    // use the Angular $http service with the following properties
    $http({
        'method': 'POST',
        'url': settings.baseURI + 'api/endpoint',
        'headers': { 'Content-Type' : 'application/json'}, // explicitly provide the content type
        // pass the data object (the Content-Type above will mean it gets implicitly encoded as JSON)
        'data': loginData
    })
    .then(
        // you have to provide two callback functions that
        // will be passed the response data after it is received.
        function successCallback(response) {
            console.log(response);
            $cookies.put('token', response.data.data.token);
            // Redirect to dashboard
            $location.path('/dashboard');
        },
        function errorCallback(response) {
            console.log("error callback");
            $scope.errors.push({
                'message': response.data.message
            });
        }
    );
};
```