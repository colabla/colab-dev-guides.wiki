#Tools
- **Angular(1.4.x)** Latest release of Angular at start of development
- **Gulp** Task runner similar to Grunt. My Gulp setup does the following: compile & minify SCSS, minify front-end JavaScript, automate tests, lint your SCSS & JavaScript (find syntax errors and force you to correct them)
- **Bower** Front-end dependency manager
- **lodash** Functional Programming and other good things. Required for some of the bigger dependencies. Useful for checking if an object is empty, among other things.
- **moment.js** Very helpful & easy-to-use library for working with dates & times.

- **Angular Google Maps ([link](https://angular-ui.github.io/angular-google-maps/#!/))** For better control over Google Maps (I LOVE this tool and encourage any dev using Angular to check it out)
- **Bootstrap CSS** (no JavaScript yet) for pretty styling. Coming soon: custom Bootstrap Theme for Agepath?
- **Angular Bootstrap Calendar ([link](https://github.com/mattlewis92/angular-bootstrap-calendar))** for manipulating a calendar in apps that use AngularJS and Bootstrap, no JQuery required (unlike ui-calendar...)! You can edit your .bowerrc to remove the JQuery dependency that comes with Bootstrap (this is one of a few bugs in this dependency but I think it shows some promise for the future)
- **Mocha** for unit and CRUD testing!
- **Karma** for client-side testing (more to come)
- **Protractor, PhantomJS** for e2e testing (more to come)
- **Angular UI Router** for front-end routing. I found this link VERY helpful for figuring out how to set up my routes: [ui router faq](https://github.com/angular-ui/ui-router/wiki/Frequently-Asked-Questions#how-to-set-up-a-defaultindex-child-state)

#About Vertical Folder Structure
Prior to beginning this project, I read MEAN Web Development by Amos Haviv. I can share my login info for the eBook if you are interested. In Chapter 3 there is a great section that explains Vertical Folder Structure. The vertical folder structure places all of your features in a **modules** folder at root. Each feature folder has a **client** folder and **server** folder. Each of these folders contains all of the [client, server]-side files for that feature. It comes in handy when working on one feature in isolation because all of your front-end and back-end code for that feature is in its own folder. The most confusing thing to me about Vertical Folder Structure is pattern-matching your paths in Gulp.

There is one other slightly confusing thing: how do you locate your models? Generally (with the exception of "core"), a folder in the "modules" folder will be named after either a model or a socket. This is how one can find all of the models for the project. In addition, requiring a model in a different folder (for example, requiring use of the User model in your "articles" folder) is as simple as mongoose.model("Name-of-model").

#Mocha Testing

Mocha is used to test your server-side code. Generally, this will be used for unit testing your models (making sure that models save only when required fields are filled, fields with restricted values only use permitted values, fields that should be unique across all instances are in fact unique). It can also be used to test the CRUD of a model (can the model be appropriately/successfully created, viewed, updated, deleted according to specs?). I have attached the 'test' task to Gulp so that you are constantly running your tests.

#Setster API
AgePath v1 makes heavy use of Setster. Each Company on Setster has many Locations (each with its own id). Each Location has and belongs to many Services (each with its own id). For each Service available at a Location, there are many Availabilities, which you can get for either a specific day or week. The documentation goes into further detail and you will want to be familiar with the responses you get for the different endpoints so you can leverage Setster in an efficient manner. If you have any questions feel free to talk with Stavo as he is in touch with the Setster team.

The Setster API documentation defines eight entities: Account, Location, Employee, Service, Appointment, Client, Availability, and Time Zone. Some entities have required fields upon creation and the documentation should hopefully be updated to reflect those requirements. Per the documentation, to query some of these entities, you must use a _data_ param. This could be clearer in the documentation but the _data_ param is the string representation of a JSON object... so, rather than sending _obj_ as the value for the _data_ param, you should send _JSON.stringify(obj)_. I hope that makes sense!

##Other things I learned during AgePath
- the .rc files that you see (.bowerrc, .jshintrc, etc...) provide **run commands** that get executed when the corresponding task runs. So, trick these files out to do what you want/need them to do.