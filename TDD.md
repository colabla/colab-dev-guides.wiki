# NodeJS Testing with Mocha

## Examples of Mocha Unit tests

(unit tests ... for our models)
Our tests are usually written with a combination of "describe" and "it" blocks. "describe" will identify the name of a test suite (this outputs as one of the headers when we run our tests), while "it" will identify a test (this outputs as one of the items in our checklist when we run our tests). So our test suite is like the name we give to a list (and you can nest lists within lists) while the tests are the things that add up to show us how many of our tests are passing, failing, whatever.

    var should = require('should'),
    mongoose = require('mongoose'),
    User = mongoose.model('User');
    /**
    * Globals
    */
    var user;

    /**
     * Unit tests
     */
    describe('User Model Unit Tests:', function () {
      before(function (done) {
        user = new User({
          firstName: 'James',
          lastName: 'McGill',
          displayName: 'James McGill',
          companyTitle: 'James McGill Esq.',
          email: 'james@jamesmcgill.com',
          password: 'saulgoodman',
          provider: 'local', // PassportJS field
        });
        done();
      });
      describe('Method Save', function () {
        it('should be able to save without problems', function (done) {
          var u = new User(user);
          u.save(function(err){
            should.not.exist(err);
            u.remove(done);
          });
        });
      });
      afterEach(function(done){
        done();
      });
      after(function (done) {
        User.remove().exec(done);
      });
With unit tests, I like to write at least one test that checks if a model (such as User above, or could be something like Article or Quiz) will save without any errors in business logic (a good example of this is the test above). Then, I check for a healthy balance of flaws; as an example maybe email is required and User u tries to get created without an email. So the next test we would write would be almost identical to the test above and might look like the block below.


Note how in the example above, we use **should.not.exist(err)**, while in the example below, we use **should.exist(err)** to test for the absence and presence of an error with saving, respectively.


    it('should require an email when saving', function (done) {
      var u = new User(user);
      u.email = '';
      u.save(function(err){
        should.exist(err);
        u.remove(done);
      });
    });


## Examples of Mocha Testing Routes that intercept HTTP Requests

We can also test routes in our app. Usually these routes will initiate a controller action that does something to the instances of the models in our app. Sometimes these routes will do this, and/or, they will make an http call to a website outside of our app. Perhaps we want to GET all of the photos in our Instagram feed. Or POST a Tweet. We can test routes in our app like this (that help us post a tweet) by intercepting the HTTP request; we don't want to POST a tweet every time we test this feature. But, we can start the test by saying that if later in the test we make an http call to a specified Twitter API endpoint, we should intercept the call (not post a tweet) and spoof the response (assume that the response will look something like the response that we can see in the Twitter API Documentation).

## AngularJS Testing with Jasmine & Karma

Jasmine is the testing framework. Karma is the preferred Angular test runner that allows you to test your JavaScript code without a browser. Jasmine can be used to test plain JavaScript as well as Angular and probably many other front-end frameworks.

The easiest place in my opinion to get started with testing your Angular app is in your Angular controllers. You can test that certain values on the controller scope (or as it likes to call itself, $scope) are initialized and/or have a specific default value. Check the following example code:

    // home.client.controller.tests.js
    (function() {
      describe('HomeController', function() {
        var scope, HomeController, $state;
        beforeEach(module(ApplicationConfiguration.applicationModuleName));
        beforeEach(inject(function ($controller, $rootScope, _$state_) {
          scope = $rootScope.$new();
          $state = _$state_;
          
          HomeController = $controller('HomeController', {
            $scope: scope
          });
        }));
        
        it('should default number of clicks in the blue box to zero', function() {
          expect(scope.blueBoxClicks).toEqual(0);
        });
      });
    })();

You can write a ton of tests like the blue box test above to check if $scope variables are initialized (.toBeDefined()), defaulting appropriately (.toEqual(0)), and so forth.


## External Resources

[Testing NodeJS with Mocha + Chai](http://mherman.org/blog/2015/09/10/testing-node-js-with-mocha-and-chai)