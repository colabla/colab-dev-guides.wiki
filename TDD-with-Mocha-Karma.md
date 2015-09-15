## Examples of Mocha Unit tests

(unit tests ... for your models)
Your tests will usually fit into a confusing combination of "describe" and "it" blocks. "describe" will identify the name of a test suite (this outputs as one of the headers when you run your tests), while "it" will identify a test (this outputs as one of the items in your checklist when you run your tests). So your test suite is like the name you give to a list (and you can nest lists within lists) while the tests are the things that add up to show you how many of your tests are passing, failing, whatever.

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
With unit tests, I like to write at least one test that checks if a model (such as User above, or could be something like Article or Quiz) will save without any errors in business logic (a good example of this is the test above). Then, check for a healthy balance of flaws; as an example maybe email is required and User u tries to get created without an email. So the next test you would write would be almost identical to the test above and might look like the block below.

    it('should require an email when saving', function (done) {
      var u = new User(user);
      u.email = '';
      u.save(function(err){
        should.exist(err);
        u.remove(done);
      });
    });