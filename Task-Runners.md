## Grunt

http://gruntjs.com/

Example Gruntfile.js:

```javascript
module.exports = function(grunt) {
  grunt.initConfig({
    pkg: grunt.file.readJSON('package.json'), // expose package.json to run scripts or check deps
    libs: 'public/src/assets/libs/', // directory for Bower packages, set in .bowerrc file
    clean: {
      all: {
        src: ['public/dist/*', '!public/dist/img'] // remove all dist assets except images, run on start
      }
    },
    sync: {
      build: { // copy images from src to dist
        files: [{
          cwd: 'public/src/assets/img', // current working direct, source of images
          src: '**', // target any file placed in cwd
          dest: 'public/dist/img', // sync destination
          pretend: true,
          verbose: true
        }]
      }
    },
    jshint: {
      all: ['public/src/app/**/*.js', 'public/src/assets/js/**/*.js'] // lint all front-end JS files
    },
    uglify: {
      build: {
        files: {
          'public/dist/js/app.min.js': ['public/src/app/**/*.js'], // min all app files into app.min.js
          'public/dist/js/libs.min.js': [/* list all library src JS files */], // min all library files into libs.min.js
        }
      }
    },
    sass: {
      build: {
        files: {
          'public/dist/css/styles.css': 'public/src/assets/sass/styles.scss' // compile SASS to CSS, use @import partial to concat into styles.scss ORDER MATTERS
        }
      }
    },
    watch: { // run task based on file changes
      sass: {
        files: ['public/src/assets/sass/**/*.scss'],
        tasks: ['sass']
      },
      js: {
        files: ['public/src/**/*.js'],
        tasks: ['jshint', 'uglify']
      }
    },
    nodemon: { // restart server automatically on back-end changes
      dev: {
        script: 'server.js'
      }
    },
    concurrent: {
      tasks: ['nodemon', 'watch', 'sync'] // allow these tasks to be non-blocking and run in conjunction
    }
  });
  grunt.loadNpmTasks('grunt-contrib-jshint');
  grunt.loadNpmTasks('grunt-contrib-uglify');
  grunt.loadNpmTasks('grunt-sass');
  grunt.loadNpmTasks('grunt-contrib-watch');
  grunt.loadNpmTasks('grunt-contrib-clean');
  grunt.loadNpmTasks('grunt-nodemon');
  grunt.loadNpmTasks('grunt-concurrent');
  grunt.loadNpmTasks('grunt-sync');

  grunt.registerTask('default', ['clean:all', 'jshint', 'uglify', 'sass', 'concurrent']); // default task is run on startup and runs concurrent task
};
```



## Gulp

www.gulpjs.com

    // gulpfile.js
    // 'use strict';

    /**
     * Module dependencies.
     */
    var _ = require('lodash'),
      defaultAssets = require('./config/assets/default'),
      testAssets = require('./config/assets/test'),
      gulp = require('gulp'),
      gulpLoadPlugins = require('gulp-load-plugins'),
      runSequence = require('run-sequence'),
      plugins = gulpLoadPlugins(),
      Server = require('karma').Server,
      path = require('path');

    // Set NODE_ENV to 'test'
    gulp.task('env:test', function () {
      process.env.NODE_ENV = 'test';
    });

    // Set NODE_ENV to 'development'
    gulp.task('env:dev', function () {
      process.env.NODE_ENV = 'development';
    });

    // Set NODE_ENV to 'production'
    gulp.task('env:prod', function () {
      process.env.NODE_ENV = 'production';
    });

    // Nodemon task
    gulp.task('nodemon', function () {
      return plugins.nodemon({
    		script: 'server.js',
        nodeArgs: ['--debug'],
        ext: 'js,html',
        watch: _.union(defaultAssets.server.views, defaultAssets.server.allJS, defaultAssets.server.config)
      });
    });

    // Watch Files For Changes
    gulp.task('watch', function() {
      // Start livereload
      plugins.livereload.listen();

      // Add watch rules
      gulp.watch(defaultAssets.server.gulpConfig, ['jshint']);
      gulp.watch(defaultAssets.server.views).on('change', plugins.livereload.changed);
      gulp.watch(defaultAssets.server.allJS, [ 'jshint', 'build']).on('change', plugins.livereload.changed);
      gulp.watch(defaultAssets.client.views).on('change', plugins.livereload.changed);
      gulp.watch(defaultAssets.client.js, ['jshint', 'build']).on('change', plugins.livereload.changed);
      gulp.watch(defaultAssets.client.css, ['csslint']).on('change', plugins.livereload.changed);
      gulp.watch(defaultAssets.client.sass, ['sass', 'csslint']).on('change', plugins.livereload.changed);
      // gulp.watch(testAssets.tests.server, ['test']).on('change', plugins.livereload.changed);
    });

    // CSS linting task
    gulp.task('csslint', function (done) {
      return gulp.src(defaultAssets.client.css)
        .pipe(plugins.csslint('.csslintrc'))
        .pipe(plugins.csslint.reporter())
        .pipe(plugins.csslint.reporter(function (file) {
          if (!file.csslint.errorCount) {
            done();
          }
        }));
    });

    // JS linting task
    gulp.task('jshint', function () {
      return gulp.src(_.union(defaultAssets.server.gulpConfig, defaultAssets.server.allJS, defaultAssets.client.js, testAssets.tests.server, testAssets.tests.client, testAssets.tests.e2e))
        .pipe(plugins.jshint())
        .pipe(plugins.jshint.reporter('default'))
        .pipe(plugins.jshint.reporter('fail'));
    });


    // JS minifying task
    gulp.task('uglify', function () {
      return gulp.src(defaultAssets.client.js)
        .pipe(plugins.ngAnnotate())
        .pipe(plugins.uglify({
          mangle: false
        }))
        .pipe(plugins.concat('application.min.js'))
        .pipe(gulp.dest('public/dist'));
    });

    // CSS minifying task
    gulp.task('cssmin', function () {
      return gulp.src(defaultAssets.client.css)
        .pipe(plugins.cssmin())
        .pipe(plugins.concat('application.min.css'))
        .pipe(gulp.dest('public/dist'));
    });

    // Sass task
    gulp.task('sass', function () {
      return gulp.src(defaultAssets.client.sass)
        .pipe(plugins.sass())
        .pipe(plugins.rename(function (file) {
          file.dirname = file.dirname.replace(path.sep + 'scss', path.sep + 'css');
        }))
        .pipe(gulp.dest('./modules/'));
    });

    // Mocha tests task
    gulp.task('mocha', function (done) {
      // Open mongoose connections
      var mongoose = require('./config/lib/mongoose.js');
      var error;
      mongoose.loadModels();
      // Connect mongoose
      mongoose.connect(function() {
        // Run the tests
        gulp.src(testAssets.tests.server)
          .pipe(plugins.mocha({
            reporter: 'nyan',
            timeout: 6000
          }))
          .on('error', function (err) {
            // If an error occurs, save it
            error = err;
          })
          .on('end', function() {
            // When the tests are done, disconnect mongoose and pass the error state back to gulp
            mongoose.disconnect(function() {
              done(error);
            });
          });
      });

    });

    // Karma test runner task
    gulp.task('karma', function (done) {
      new Server({
        configFile: __dirname + '/karma.conf.js',
        singleRun: true
      }, done).start();
    });

    // Selenium standalone WebDriver update task
    gulp.task('webdriver-update', plugins.protractor.webdriver_update);

    // Protractor test runner task
    gulp.task('protractor', function () {
      gulp.src([])
        .pipe(plugins.protractor.protractor({
          configFile: 'protractor.conf.js'
        }))
        .on('error', function (e) {
          throw e;
        });
    });

    // Lint CSS and JavaScript files.
    gulp.task('lint', function(done) {
      runSequence('sass', ['csslint', 'jshint'], done);
    });

    // Lint project files and minify them into two production files.
    gulp.task('build', function(done) {
      runSequence('env:dev' ,'lint', ['uglify', 'cssmin'], done);
    });

    // Run the project tests
    gulp.task('test', function(done) {
      runSequence('env:test', ['mocha'], done);
    });

    // Run the project in development mode
    gulp.task('default', function(done) {
      runSequence( 'env:dev', 'lint', ['nodemon', 'watch'], done);
    });

    // Run the project in debug mode
    gulp.task('debug', function(done) {
      runSequence('env:dev', 'lint', ['nodemon', 'watch'], done);
    });

    // Run the project in production mode
    gulp.task('prod', function(done) {
      runSequence('build', 'env:prod', 'lint', ['nodemon', 'watch'], done);
    });
