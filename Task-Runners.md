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