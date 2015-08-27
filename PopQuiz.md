### Tools Used: ###

**Angular (1.3.X)**: front-end framework made for building single page apps

**Bower**: package manager to separate back-end Node packages from front-end packages

**Grunt**: task-runner-> compiles SCSS, lints JS, minifies assets, builds JSON templates from HTML

**Node**: back-end server, serves the HTML file that downloads and inits the Angular app, also provides an API to connect the front-end to the data

**MongoDB**: document style nosql database, I recommend writing queries for the ORM (mongoose) as closely to direct mongo database commands as possible

**lodash**: functional programming brought to JS, invaluable in increasing readability and decreasing time spent writing custom smart iterators / predicates

Here are some things that I found to be essential in getting PopQuiz built:

Don't use jQuery: also, try to not even use angular.element except when absolutely necessary. The mindset of Angular is to move away from direct DOM manipulation in favor of having mutable objects living in scoped controllers that dictate how the DOM is rendered. $.addClass().removeClass() can easily be replaced by binding your DOM element to a controller's scope with the ng-class directive.

UI-Router: Absolute must for complex routing and state management in Angular. Handles nested states incredibly well and has a method resolve() that greatly eases fetching asynchronous data that a controller depends on.

Promises: You should definitely become comfortable with JS Promise objects and API over passing callback functions as soon as possible. Next level async handling, yo. Angular provides a great object, $q which is based off of the javascript Q library I also use in my back-end. You should take great pains to read docs of high-level APIs to see what async functions return Promise objects that are callable (you'll see in files I haven't refactored in PopQuiz that I was a super noob and wrapper $http calls in the $q object). Most importantly, Promises can almost always save us from a water-fall style impossible to trace nested callback() by passing a Promise object in async calls which is chainable.

Angular's 'Controller as' declaration: This goes hand-in-hand with nesting states in Angular. In the view, all your controllers are now bound to a name, and you can reference parent controllers by their name.

Some thoughts on organization:
At the root level for the Angular app, I create my app.js file which holds the base module and lists as dependencies all other components and handles global config. On the same level, I have an app.parent.js file which holds an angular module that is meant to serve as the "parent" state to all other components. I declare the controller for this module as "main" and inject globally applicable re-usable functions and objects (ex. isLoggedIn, curentUser, and classes that can change the DOM body). In child states (every module is declared as child state of Main), these vars are referenced by main.VAR_NAME in views, and $scope.main.VAR_NAME in controllers. I've also found this to be a pretty useful place to attach global listeners such as when route change occur or when socket.io events come in.

I have a directory 'components' on the same level as app.js and app.parent.js. Inside components are the different pieces of the app that a user will be able to interact with. At the top level of components, I have more directories representing each general component. By writing a file that configures the UI-Router state, we can give all sub-components access to shared dependencies without having to rewrite it on a per sub-component basis.
