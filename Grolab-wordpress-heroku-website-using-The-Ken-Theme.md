### Description
This [website](http://blog-grolab.herokuapp.com/) is a wordpress(version 4.1.1) website hosted for free on heroku. It is based off of this [wordpress-heroku](https://github.com/mhoofman/wordpress-heroku) template that I cloned and used to deploy quickly. But first before deploy set up local development on [OS-X](https://github.com/mhoofman/wordpress-heroku/wiki/Setting-Up-a-Local-Environment-on-Mac-OS-X) or [Linux(Apache)](https://github.com/mhoofman/wordpress-heroku/wiki/Setting-Up-a-Local-Environment-on-Linux-(Apache)) and inside the themes directory add custom theme folder and install plugins related to the theme (important before you deploy to heroku because heroku will not unpack or write files so plugin installs need to be handled locally). I used The Ken Theme in this project. I recommend to not update wordpress as it may not be compatible wit The Ken Theme. I was unsuccessful when I upgraded to the newest version of wordpress. 

### Software used in Grolab Blog
* MAMP (local development) [Download it launch free version](https://www.mamp.info/en/downloads/)    
* Postgres DB [Download it setup local DB ](http://postgresapp.com/) for OS-X
* The Ken Theme 
* [mhoofman/wordpress-heroku](https://github.com/mhoofman/wordpress-heroku) 
* AWS S3 (to store images see Setup below)
* Sendgrid (to send emails from heroku see Setup below)

### Setup 
1. Clone [mhoofman/wordpress-heroku](https://github.com/mhoofman/wordpress-heroku)
2. Follow steps in mhoofman/wordpress-heroku readme(in short as follow)
    1. <code>heroku create your-app-name</code>
    2. <code>heroku addons:create heroku-postgresql</code> (free version)
    3. <code>heroku pg:promote HEROKU_POSTGRESQL_INSTANCE</code> (the heroku-pg-instance is found after the word Creating... from step 2)
    4. <code>heroku addons:create sendgrid:starter</code>
    5. <code>git checkout -b production</code> (you will push to deploy from this branch but not yet)
    6. Go here to get special wordpress keys and copy and paste the whole block to your wp-config-sample.php file over the empty block. Now stop deploy process and install theme plugins locally. 
3. [Setup DB to install wordpress locally.](https://github.com/mhoofman/wordpress-heroku/wiki/Setting-Up-a-Local-Environment-on-Mac-OS-X) 
4. Add Ken Theme folder to wp-content/themes
5. Sign In go to dashboard activate The Ken Theme install required plugins.(Envato toolkit and Visual Composer)
6. Back to mhoofman/wordpress-heroku readme steps
   1. Configure Wordpress keys to heroku. example 
  <blockquote>heroku config:set AUTH_KEY='put your unique phrase here' \
  SECURE_AUTH_KEY='put your unique phrase here' \
  LOGGED_IN_KEY='put your unique phrase here' \
  NONCE_KEY='put your unique phrase here' \
  AUTH_SALT='put your unique phrase here' \
  SECURE_AUTH_SALT='put your unique phrase here' \
  LOGGED_IN_SALT='put your unique phrase here' \
  NONCE_SALT='put your unique phrase here'</blockquote>
You can also go to your heroku account click on app/settings click on config vars and add them that way as well. 
    2. Deploy the app! <code>git push heroku production:master</code>
7. Install wordpress sign in activate Ken and activate all the plugins. (There may be some funny text on the homepage after the visual composer plugin is activated which comes with The Ken Theme. See problems/solutions below.)