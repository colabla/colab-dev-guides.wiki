# [ReactJS](https://facebook.github.io/react/) #

### How to use this guide ###

* This guide is not a full React tutorial. Instead, it is a collection of tips, tools, and resources meant to aid in development of a Colab project that might benefit from a robust front-end framework.

### A little about React ###

* React is a front-end JavaScript framework from Facebook. In React, a page is comprised of reusable component parts--collections of HTML and controlling JavaScript--that are (ideally) self-contained and independent of other components so that they may be plugged-in or detached at will. In other words, I find components in React are like JavaScript modules, or objects in an object-oriented language. A framework like this is *so* nice to use because it can really DRY up one's code, providing a way for an adept coder to create a truly sexy front-end codebase.

### My experience ###

* My experience with ReactJS has solely been in the context of using the React package for [Meteor](https://www.meteor.com/), which combines the two frameworks by replacing the need to use Meteor's Blaze templating language in favor of React and [JSX](https://facebook.github.io/jsx/).

### General guidelines & tips ###

* React is a purely front-end solution! This means it is not a full-stack solution, and one should be using it with another framework. At Colab, [we have used it paired with Meteor](https://github.com/colabla/mooch/blob/gwitwer/README.md), and have another project in the works built on top of Node.js. Apparently Ruby on Rails can pair with it, but I don't know why you would ever willingly choose to do things that way.

* One of the integral ideas to React is that it uses a ["Virtual DOM"](https://facebook.github.io/react/docs/working-with-the-browser.html), a feature that is constantly keeping track of the state of one's app, and changing rendered content as required *without* the inconvenience of page reloads. This means that most of the time, JQuery is **not** going to be your friend! To me, it just smells bad: in React, one is working with the Virtual DOM, so it is best to operate within those constraints (whenever possible!) and avoid using JQuery (which works on the actual DOM) if a feature of React could work instead.

* Any reactive piece of code one is going to use more than once should be in its own component. Of course, this is neither a new idea nor alway easy to pull off, but it can save a lot of development time & headache down the line.

* Methods or blocks of JSX that need to be used multiple times but are **not** especially reactive do not need to be their own components. This is purely my opinion from my experience, but it stands to reason that it is a waste of time & performance to declare a separate React class (i.e. create a component) to handle some small piece of an application that really only needs a shared method. For example, if I have a small block of HTML that should or should not be rendered based on some simple true/false value, why create a new React class-- with all of its weight-- when a method in some shared object would suffice just as well? I am writing this without a full understanding of what goes on under the hood in React, but unless it is actually **faster** to use React components than a simple JSX method, it stands to reason that one would simply use an external module for utility functions to keep an app as light-weight as possible.

* Mixins can be one's friend as well. I find they are especially useful when one has several components that all share a lot of logic but may be rendered differently or have different controlling methods. I think of them like [abstract classes](http://www.javacoffeebreak.com/faq/faq0084.html) in Java, whereas components are more like a complete object. **However:** [mixins are on the way out](https://medium.com/@dan_abramov/mixins-are-dead-long-live-higher-order-components-94a0d2f9e750)! And it makes sense: they are essentially a hybrid of the two reusable types (React components & external modules) described above.

### Common Problems ###

*TODO*

### Tools to use ###

* Meteor
* FlowRouter (for Meteor + React)
* ??
	
### External resources ###

* [Lynda's React Tutorial](http://www.lynda.com/React.js-tutorials/Up-Running-React.js/379264-2.html), about 2hrs long (Colab has access, PM @george)
* [Meteor's React + Meteor to-do app tutorial ](http://tutorial-viewer.meteor.com/tutorial/0/react)