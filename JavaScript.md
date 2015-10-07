JavaScript powers the web. It is a unique and absolutely necessary programming language in that all modern browsers are shipped with support to allow JavaScript to communicate with the DOM which includes rendered HTML (document) and page properties (window).

## What can it do?

JavaScript gives you full control of your webpage in ways that HTML and CSS are not equipped to handle. It can respond to events, perform actions based on logic, compute values, and even make changes to the HTML.

The number of use cases is incredibly vast and really, the best I can say about it is whatever can't be handled in HTML5 and CSS3 can be handled by JavaScript. A few (_very_ few) use cases that are incredibly common are:
* "Listen" to events (clicks, timed actions, input change, etc.)
* Change the view
* Call a RESTful API from the client
* String together complex animations (that would be cumbersome to do in CSS3)
* Detect page properties (URL string, cookies, localStorage, etc.)
* Tons more, go out and experiment!

## Need to know's

### Single Threaded implementation and the Event Loop

"Single threaded" is exactly what it sounds like, **there is only one single thread executing your JavaScript.** The thread is constantly running in a loop, processing all _synchronous_ actions immediately and sequentially, while placing all _asynchronous_ actions onto a dedicated message queue, which get popped on the appropriate run, or _tick_, of the loop. **Ta-da! Event Loop.**

What do I mean by "synchronous actions"? Synchronous actions are things that can be called and provide a return immediately. These are run one at a time sequentially such that the thread halts execution of a synchronous action until the synchronous actions before it have completed.

Example:

    var a;
    console.log(a);
    a = 5;
    console.log("HARLO WARLD!");
    console.log(a);

Everything here is synchronous and will fire off one by one as expected.

    undefined
    HARLO WARLD!
    5

Now the fun part:

### Asynchronous / AJAX ###

We know synchronous actions on the event loop execute in order, but what about **asynchronous** actions? Asynchronous actions are those that are placed on the event loop's queue to be executed on a tick some time after the current run.

The typical pieces of basic asynchronous JavaScript functions are:

1. A synchronous action that registers work which cannot be immediately returned (ex: HTTP requests, setTimeout)
2. A callback function or trigger that is placed on the next tick of the event loop, after the result of the work does return

Example:

    function exampleCallback() {
      console.log("THIS FUNCTION GETS CALLED SYNCHRONOUSLY ONCE THE APPROPRIATE TICK IS PROCESSED!");
    };

    setTimeout(exampleCallback, 1000);

Basically, what's happening is that after 1000ms (1 second), the `exampleCallback()` function will be fired and we can see our console printout. More in depth:

* Our event loop reads the written code top to bottom.
* Initializing our variable `exampleCallback` is written first, so the assignment takes place.
* `setTimeout` runs synchronously, starting a timer and registering that `exampleCallback` will eventually be called.
* After 1000ms, `exampleCallback` is placed on the next tick, and is executed synchronously after any current blocking synchronous actions are completed.

**NOTE:** In this example, we used `setTimeout` set to 1 second. However, this does not mean that `exampleCallback` will be executed _exactly_ after 1 second. What actually happens is that after 1 second, `exampleCallback` is queued up and popped on the next tick. The next tick cannot occur until all actions on the current tick have completed. So, if a page/browser is still processing synchronous work by the time 1 second is up, the callback will not execute until these are completed. You can try out the following modified `setTimeout` example:

    var start;
    (function register() {
      start = new Date();
      setTimeout(function() {
        var end = new Date();
        console.log((end-start), "<-- Should be 1000");
        register();
      }, 1000);
    }());

Now that I've spammed your console, you should hopefully notice slight fluctuations in the exact ms difference. If you try this on a page with a lot of effects and code being run, the discrepancies become more noticeable. You can also see much larger gaps if you change tabs while this is running (browser work is also blocking, hence you may notice on sites that ask you to wait certain time periods that the timer goes screwy if you decide to stick it to the man and browse a different tab while waiting).

### Async Handling (Promises & Callbacks) ###

## External Resources

### Useful Libraries/Frameworks

#### Universal

[lodash](https://lodash.com/docs) - A crazy useful utility / functional programming tool that gives you easy to use syntax for iterators, bindings, comparisons, Object extensions, etc.

[q](https://github.com/kriskowal/q) - Implements asynchronous Promises. See the explanation of Promises and why they are preferred to passing callback functions for asynchronous events. (TODO!) It is important to note that in ES6, Promises are supported as a native Object.

#### Frontend

#### Backend

### Style Guides, Best Practices, Misc.

[JS Prototyping](http://sporto.github.io/blog/2013/02/22/a-plain-english-guide-to-javascript-prototypes/) - Nice explanation of OOP in JavaScript and the move to function constructors and Object.prototype

[ES6](https://babeljs.io/docs/learn-es2015/) - ES6 (or ES2015) is the newest accepted version of JavaScript. This page details out the key changes and additions that we should get comfortable with. Babel is also a transpiler that takes ES6 code you write and convert it to ES5 code for use (ES6 is not yet widely supported by all browsers).

[Ponyfoo](http://ponyfoo.com/) - An excellent in depth blog of JavaScript technical details. *Highly recommended*

[JS The Right Way](http://jstherightway.org/) - Nice little guide, great for beginners or people about to dive deep into the refactoring stage. Important to note: 'Despite the name, this guide doesn't necessarily mean "the only way" to do JavaScript.' (taken from their introduction)