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

    <!-- script includes -->
    <script src="app/lib/angular-_____.js"></script>
    <!-- et cetera -->
    <script src="app/lib/angular.js"></script>
    <!-- controllers -->
    <script src="app/FirstView/FirstController.js"></script>
    <script src="app/SecondView/SecondController.js"></script>
    <script src="app/ThirdView/ThirdController.js"></script>
</body>
</html>
```