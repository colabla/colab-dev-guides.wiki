#Tools
- **Angular(1.4.x)** Latest release of Angular
- **Gulp** Task runner similar to Grunt. My Gulp setup does the following: compile & minify SCSS, minify front-end JavaScript, automate tests, lint your SCSS & JavaScript (find errors and force you to correct them). Some of the gulp tasks are responsible for running other gulp tasks in a specific order.
- **Bower** Front-end dependency manager
- **lodash** Functional Programming and other good things. Required for some of the bigger dependencies.
- **moment.js** Very helpful & easy-to-use library for working with dates & times (formatting dates into a specific String, manipulating dates and times to calculate another date/time).
- **Angular Google Maps ([link](https://angular-ui.github.io/angular-google-maps/#!/))** For better control over Google Maps (I LOVE this tool and encourage any dev using Angular to check it out)
- **Bootstrap CSS** (no JavaScript yet) for pretty styling. Coming soon: custom Bootstrap Theme for Agepath?
- **Angular Bootstrap Calendar ([link](https://github.com/mattlewis92/angular-bootstrap-calendar))** for manipulating a calendar in apps that use AngularJS and Bootstrap, no JQuery required (unlike ui-calendar...)! You can edit your .bowerrc to remove the JQuery dependency that comes with Bootstrap (one of many bugs but this project shows promise in my opinion)
- **Angular UI Router**
- **Mocha** - for server-side unit testing. There is a task in **gulpfile.js** for running your unit tests
- **Karma** - for client-side testing
- **Protractor and PhantomJS** - for e2e testing

#About Vertical Folder Structure
Prior to beginning this project, I read MEAN Web Development by Amos Haviv. I can share my login info for the eBook if you are interested. In Chapter 3 there is a great section that explains Vertical Folder Structure. The vertical folder structure places all of your features in a modules folder at root. Each feature folder has a client folder and server folder. Each of these folders contains all of the [client, server]-side files for that feature. It comes in handy when working on one feature in isolation because all of your front-end and back-end code for that feature is in its own folder. The most confusing thing to me about Vertical Folder Structure is pattern-matching your paths in Gulp.

#Setster API
AgePath v1 makes heavy use of Setster. You can check out the docs [here](http://www.setster.com/api/docs/). To login, the username is "apidocs" (no quotes) and password is "ap1d0cs" (those are numbers 1 and 0 instead of 'i' and 'o' respectively). Each Company on Setster has many Locations (each with its own id). Each Location has and belongs to many Services (each with its own id). For each Service available at a Location, there are many Availabilities, which you can get for either a specific day or week. The documentation goes into further detail and you will want to be familiar with the responses you get for the different endpoints so you can leverage Setster in an efficient manner. If you have any questions feel free to talk with Stavo as he is in touch with the Setster team.

#Unit Testing with Mocha
Tests are important. Your unit tests should be written as you are deciding what how your models should behave. Usually it is a good practice to test-drive the fields that a model is required to have (cannot be blank) or must have unique (no other instances of this model should have the same value, such as e-mail address, username...). Will post more later.

##Other things I learned during AgePath
- the .rc files that you see (.bowerrc, .jshintrc, etc...) provide **run commands** that get configured and executed when the corresponding task runs. So, trick these files out to do what you want/need them to do.