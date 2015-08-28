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

<h4>Setup AWS - S3 to store images on heroku</h4>
1. [Setup AWS account.](https://aws.amazon.com/)
2. Log In from AWS services dashboard select Identity & Access Management to create a user.
3. Click on Users then click on Create New User in input type nameofapp click create to generate special keys and save the keys keep in safe place on your computer for later. they will only appear once after create.(IMPORTANT DO NOT PUSH THESE KEYS TO A REPO IT IS AN EXPENSIVE MISTAKE)
4. Go to services dashboard click S3 and create a bucket. Name it and select US Standard region click create.
5. Make sure all permissions are checked and saved.
6. Back to dashboard go into IAM user account to attach special policy to user. Click on the user created. Click on policies then click on Create Policy then click on Copy an AWS Managed Policy then click on AdministratorAccess and edit it with this code <blockquote>{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::BUCKETNAME",
                "arn:aws:s3:::BUCKETNAME/*"
            ]
        },
        {
            "Effect": "Allow",
            "Action": "s3:ListAllMyBuckets",
            "Resource": "arn:aws:s3:::*"
        }
    ]
} </blockquote> 
Click Create Policy. Then attach it to the User Permissions.
7. Store your AWS KEYS in your heroku account by going to the app/settings config vars click edit and name and insert keys. example use <code>AWS_ACCESS_KEY_ID</code> and <code>AWS_SECRET_ACCESS_KEY</code> this will be called from your wp-config.php file in your app so the variables should be named the same. This is the safe way to store keys don't put in your code.
8. After thats configured navigate to AWS settings in your wordpress dashboard and it should list your bucket. Select and save. Now Images uploaded to your wordpress website should go to your bucket. Check your bucket to be sure photos are being stored there after you upload an image. If not something went wrong in config process. 

<h4>Setup Sendgrid to send emails from wordpress on heroku</h4>
1. When you addon sendgrid in deployment process it automatically saves your sengrid username password in app/settings config vars.
2. Simply copy those sengrid vars and navigate to Sendgrid in wordpress dashboard and paste them in the username password inputs there and save.
3. Click test email and it will send an email to the address you installed wp with. If successful sendgrid config went well.

These steps above will get you a pretty nice wordpress site with about 10MB of free data to use. This process itself without much additions takes up about 7.5MB. Avoid uploading templates from Ken Theme as it will max out the data quickly. Just keep it simple or you can pay for more data. 

