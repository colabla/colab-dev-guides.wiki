## Examples of Mocha Unit tests

(unit tests ... for your models)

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