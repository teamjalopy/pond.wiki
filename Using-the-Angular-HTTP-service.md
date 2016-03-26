Imagine you have a form that you want to submit as a part of your request. This is a minimal example:
```html
<form>
    <input type="text" ng-model="loginUsername">
    <input type="password" ng-model="loginPassword">
    <button ng-click="submitLogin()">Log in</button>
</form>
```
Assuming some ancestor of this form, including the `body` or the `form` itself, is labelled `ng-controller="yourControllerName"` (or your routes define a controller for this view), then the corresponding controller script will look like this.

```js
$scope.submitLogin = function() {
    // build an object with the form data (note the reference of Angular model names defined in the HTML)
    var loginData = { 'username' : $scope.loginUsername, 'password' : $scope.loginPassword };

    // you can print this object to the browser console for debug purposes (very helpful)  
    console.log(loginData);
    
    // use the Angular $http service with the following properties
    $http({
        'method': 'POST',
        'url': 'http://pondedu.me/api/endpoint',
        'headers': { 'Content-Type' : 'application/json'}, // explicitly provide the content type
        // pass the data object (the Content-Type above will mean it gets implicitly encoded as JSON)
        'data': loginData
    })
    .then(
        // you have to provide two callback functions that
        // will be passed the response data after it is received.
        function successCallback(response) {
            console.log(response);
        },
        function errorCallback(response) {
            console.log("error callback");
        }
    );

};
```