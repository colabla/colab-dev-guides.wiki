### Description 
This is a step by step process of how to start building a Wordpress website for mac OS X developers. The process will include local development first using [MAMP.](https://www.mamp.info/en/downloads/) In this example I am using [the ken theme](https://artbees.net/themes/products/the-ken/) by artbees and creating a child theme to build on top of the parent theme to avoid website errors down the road. 

### Getting started 
1. Purchase your theme and download the zip file.
2. Go to [wordpress.org](https://wordpress.org/download/) download latest version of wordpress. Unzip the file and name the wordpress directory the name of your website. 
3. Download MAMP. Open it on your desktop launch free version. Point the MAMP server to the root of the new wordpress folder. Go to MAMP preferences > web server > document root then find the new wordpress folder double click on it. Go back to MAMP home and click Start Servers. MAMP should open up in your browser. If not click [Open WebStart page.](http://localhost:8888/MAMP/?language=English) Now we need to create a data-base to install wordpress locally.
4. <strong>Setting up a data-base</strong>
      * Set up a data-base by going to tools (dropdown menu) > phpMyAdmin. From there on left side menu click on New to get to the Create Database page. On the top of that page you will see a input bar that says Database name enter a name it could be test123 or anything then click create button. Best to use underscores if separating names for your DB. 
      * Add a user to the data base. Click on privileges tab at the top of the page. Then click the Add user link. Fill in Login information User name: admin_of_website , Host: Local , then click Generate button to make a password. Copy the password and paste it in ```wp-config-sample.php```. Be sure to finish making the user by scrolling down and click Go. And that is all you need to set up the data-base to work locally. 
      * Open the new wordpress folder in [sublime.](http://www.sublimetext.com/) Open ```wp-config-sample.php``` and fill in data-base information in the file.
 
```php
// ** MySQL settings - You can get this info from your web host ** //
/** The name of the database for WordPress */
define('DB_NAME', 'test123');

/** MySQL database username */
define('DB_USER', 'admin_of_website');

/** MySQL database password */
define('DB_PASSWORD', 'GENERATEDPASSWORD');

/** MySQL hostname */
define('DB_HOST', 'localhost');

/** Database Charset to use in creating database tables. */
define('DB_CHARSET', 'utf8');

/** The Database Collate type. Don't change this if in doubt. */
define('DB_COLLATE', '');

``` 
###### 4. [Go here.](https://api.wordpress.org/secret-key/1.1/salt/) To generate the special keys and salts for authentication for wordpress installation. Copy the entire code block and paste it over the existing code block in ```wp-config-sample.php```.
```php

define('AUTH_KEY',         'SPECIAL_KEY');
define('SECURE_AUTH_KEY',  'SPECIAL_KEY');
define('LOGGED_IN_KEY',    'SPECIAL_KEY');
define('NONCE_KEY',        'SPECIAL_KEY');
define('AUTH_SALT',        'SPECIAL_KEY');
define('SECURE_AUTH_SALT', 'SPECIAL_KEY');
define('LOGGED_IN_SALT',   'SPECIAL_KEY');
define('NONCE_SALT',       'SPECIAL_KEY');

```
###### 5. This is optional but it makes it harder for bots to sniff out a wordpress site if you change this line ```$table_prefix  = 'wp_';``` to anything with two initials for example ```$table_prefix  = 'cb_';```.
###### 6. Change the name of file ```wp-config-sample.php``` to ```wp-config.php```.
###### 7. <strong>Installing Wordpress</strong> - go to [http://localhost:8888/](http://localhost:8888/) to begin installing wordpress. Create a title, username, password, click install and login. Congratulations. You've installed wordpress locally! 

## Part 2 uploading the theme and creating a child theme to build on top. 

### References
[http://www.wpexplorer.com/wordpress-local-to-live/](http://www.wpexplorer.com/wordpress-local-to-live/) 
[https://www.elegantthemes.com/blog/resources/wordpress-child-theme-tutorial](https://www.elegantthemes.com/blog/resources/wordpress-child-theme-tutorial)