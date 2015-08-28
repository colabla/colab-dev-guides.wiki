### Description
This [website](http://blog-grolab.herokuapp.com/) is a wordpress(version 4.1.1) website hosted for free on heroku. It is based off of this [wordpress-heroku](https://github.com/mhoofman/wordpress-heroku) template that I cloned and used to deploy quickly. But first before deploy set up local development on [OS-X](https://github.com/mhoofman/wordpress-heroku/wiki/Setting-Up-a-Local-Environment-on-Mac-OS-X) or [Linux(Apache)](https://github.com/mhoofman/wordpress-heroku/wiki/Setting-Up-a-Local-Environment-on-Linux-(Apache)) and inside the themes directory add custom theme folder and install plugins related to the theme (important before you deploy to heroku because heroku will not unpack or write files so plugin installs need to be handled locally). I used The Ken Theme in this project. I recommend to not update wordpress as it may not be compatible wit The Ken Theme. I was unsuccessful when I upgraded to the newest version of wordpress. 

### Software user in Grolab Blog
* MAMP (local development) [Download it launch free version](https://www.mamp.info/en/downloads/)    
* Postgres DB
* The Ken Theme 
* [mhoofman/wordpress-heroku](https://github.com/mhoofman/wordpress-heroku) 
* AWS S3 (to store images see Setup below)
* Sendgrid (to send emails from heroku see Setup below)
