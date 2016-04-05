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

If you forget to add a controller file here, your controller won't automatically work and neither will your routes.


