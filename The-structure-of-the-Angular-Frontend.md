## File Structure

Consider a more generalised version of our application's Angular frontend structure, as demonstrated by this file tree:

```
📁 public
    📄 index.html
    📁 app
        📄 app.js
        📁 lib
            📄 angular-route.js
            ...
            📄 angular.js
        📁 common
            📄 FirstSecondTemplate.html
        📁 FirstView
            📄 FirstPartial.html
            📄 FirstController.js
        📁 SecondView
            📄 SecondPartial.html
            📄 SecondController.js
        📁 ThirdView
            📄 ThirdTemplate.html
            📄 ThirdController.js
```

This may seem overwhelming at first, but it is an attempt to avoid an extremely cluttered `index.html` and `app.js` file. The separation of views and their controllers also improves the GUI team's ability to collaborate simultaneously while avoiding conflicting edits. Let's look at each file.

## index.html

```html
<!doctype html>
<html lang="en">
<head> ... </head>
<body ng-app="myApp">

    <div ng-view></div>
    
    <!-- first, Angular itself -->
    <script src="app/lib/angular.js"></script>
    <!-- then, Angular libraries -->
    <script src="app/lib/angular-_____.js"></script>
    <script src="app/lib/angular-_____.js"></script>
    ...
    ...
    <!-- controllers -->
    <script src="app/FirstView/FirstController.js"></script>
    <script src="app/SecondView/SecondController.js"></script>
    <script src="app/ThirdView/ThirdController.js"></script>
</body>
</html>
```

This is a reduction of the actual `index.html`, but it shows the most critical points for making it work with Angular.

- Defining a container element, in this case, `<body>`, as the app scope by giving it the `ng-app="myApp"` property, where `myApp` is our app identifier,
- Having an element serve as the `ngView` container by giving it the `ng-view` property
- Including all the necessary Javascript:
    - First, Angular itself
    - Then, Angular libraries
    - Last, your Controllers

*Nota Bene:* If you forget to add a controller file here, your controller won't automatically work and neither will your routes. If you include JS out of order, you'll get cryptic error messages in your Web Inspector.

## app.js

The `app` file is the glue of your Angular project. In simpler apps, you could put all the controllers right into this file, and **most online tutorials may show this format. Avoid it.** Our `app.js` is much more minimal, and all it does is define library and controller dependencies.

```js
'use strict';

// create the app, which is just another Angular module
// with a special name that we pick (our app identifier).
// The first argument to angular.module is the name,
// and the second is the dependency array.

var app =
angular.module('myApp', [
    'ng____',
    'ng____',               // your library dependencies
    'ng____',
    'myApp.FirstView',
    'myApp.SecondView',     // your controller dependencies
    'myApp.ThirdView'
])

// Note that the previous line has no semicolon, and the
// next has no beginning. Angular lets us conveniently
// chain functions like 'module', creating the module,
// followed by 'config', which configures the returned
// module.

// This config statement takes one argument: an array
// called a dependency injection array. This follows
// the following form:
//
// [ 'dependency1', 'dependency2', ... , function(dependency1, dependency2) { } ]
//
// where the first `n` array elements are strings with the names of your
// dependencies and the last element is an anonymous function whose arguments
// match the strings in name, number, and order.

// What we're doing is injecting the $routeProvider from ngRoute (to handle
// page routing) and telling it only one thing: if no known route is given,
// redirect to the root route '/'. We haven't set other routes yet, but when
// we do, they will be added into the rules list, with this being the 'fallback'
// or 'default' rule.

.config(['$routeProvider', function($routeProvider) {
        $routeProvider.otherwise({ redirectTo: '/' });
}])

// Lastly, we're defining an Angular value dependency called `settings` that
// can be injected into controllers just like any other dependency, and
// we're providing it some useful configurations that we want to be available
// throughout the app.

.value('settings',{
    'baseURI': 'http://pond.dev/'
});
```
