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
    'myApp.SecondView',     // your controller dependencies.
    'myApp.ThirdView'       // If you forget to add your new controller here,
])                          // stuff WON'T WORK!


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

# Views

Now we have the views. Before we step into the related files, we have to explain the structure of our app. All views will be displayed in `index.html` within the element that we've defined as the `ng-view`, but aside from that, we can make pages look pretty different through templating. Here is the templating situation for our app:

- **FirstView** will use **common/FirstSecondTemplate.html** with the **FirstPartial.html** partial.
- **SecondView** will use **common/FirstSecondTemplate.html** with the **SecondPartial.html** partial.
- **ThirdView** will use **ThirdTemplate.html**.

So `FirstView` and `SecondView` share a view: this is useful when not a lot changes between pages. On Pond, we've done this with our `HomeView` and our `LoginView`. They share a view template, and all they change is a _partial_, which is a file that's included _within_ the view. Because the template is shared, we put it in `/app/common`.

The `ThirdView` has its own view template, so we store it within the `/app/ThirdView` folder.

Now, let's delve into all the files that make this system work:

## common/

### common/FirstSecondView.html

```html
<!-- FirstSecond shared header material -->
<ng-include src="pagePartial"></ng-include>
<!-- FirstSecond shared footer material -->
```

Recall that `FirstSecondView` doesn't need to be a full html document with `<head>` and `<body>`, it's already being contained within `index.html` in the `ng-view` element, so it only contains the material that's shared between First- and Second- views, with an `ng-include` element in the middle. Notice that in the `src` attribute, we don't name a real file, but instead an Angular variable, `pagePartial`. This is the secret sauce of the common template — while both First and Second share this template, depending on who the Controller is, they can set that `pagePartial` variable to a different file so that their corresponding routes look different.

## FirstView/

The `FirstView` folder contains two files: `FirstController.js` and `FirstPartial.html`.

### FirstView/FirstController.js

```js
'use strict';

// Here we create the view as a module,
// which we list as an app module dependency in app.js

angular.module('myApp.FirstView', ['depend1','depend2'])

// Now we define the relevant route(s) for this view.
// We tell the router to use this module's controller, defined
// below, and the common template, when the route is /first-view.
// Recall this dependency injection format as explained in app.js.

.config(['$routeProvider', function($routeProvider) {
    $routeProvider.when('/first-view', {
        templateUrl: 'app/common/FirstSecondTemplate.html',
        controller: 'FirstController'
    });
}])

// Define the controller (think of it as a class). It will probably
// have a lot of dependencies, and all of these dependencies need to
// be also listed in the app.js dependency list at the beginning.
// If you forget to include the .js file for one or more of these
// libraries, you'll get bad errors.

// At a minimum, we include $scope, which lets the properties and methods
// defined in this controller become accessible from expressions in the View 
// with things like ng-click, ng-if, ng-show/ng-hide, and {{expression}} format
// template directives.

.controller('FirstController', ['$scope', 'settings', // note how we include our settings value dependency
function($scope, settings) {
    $scope.viewName = 'FirstView'; // a controller property that we access with {{expression}}

    $scope.didTheThing = false;           // a controller property
    $scope.firstViewThing = function() {} // a controller method
}]);
```

### FirstView/FirstPartial.html

```html
<p>This is the content unique to {{viewName}}. It will be contained within FirstSecondTemplate, then the index.html file.</p>

<a href="#/second-view">Go to Second View</a><!-- note the hash symbol in the HTML link -->

<button ng-click="firstViewThing()">Do the first view thing</button>
```

## SecondView/

### SecondView/SecondController.js

```js
'use strict';

angular.module('myApp.SecondView', ['depend1','depend2'])

.config(['$routeProvider', function($routeProvider) {
    $routeProvider.when('/second-view', {
        templateUrl: 'app/common/FirstSecondTemplate.html',
        controller: 'SecondController'
    });
}])

.controller('FirstController', ['$scope', 'settings',
function($scope, settings) {
    $scope.viewName = 'SecondView';
    $scope.didTheThing = false;
    $scope.secondViewThing = function() {}
}]);
```

### SecondView/SecondPartial.html

```html
<p>This is the content unique to {{viewName}}. It will be contained within FirstSecondTemplate, then the index.html file.</p>

<a href="#/first-view">Go to First View</a><!-- note the hash symbol in the HTML link -->

<button ng-click="secondViewThing()">Do the second view thing</button>
```

