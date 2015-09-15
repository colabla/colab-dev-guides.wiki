## What is it?

Elastic Beanstalk is a great tool for service-managed deployments. Think of it like a Heroku for AWS. Elastic Beanstalk automatically detects your app type (NodeJS, RoR, Sinatra, PHP, etc.) and builds the necessary cloud-services to get it up in the web. It provides an easy web interface (and CLI tool) to manage your environment with actions including:

* Hot update environment variables
* View logs for deployment / run-time
* Statically set the number (and type) of EC2 instances serving your app
* Set dynamic EC2 instances that start-up on timed schedules or when load reaches a certain point
* Create multiple environments to place workers

## When do I use it?



## Why shouldn't I use it?

Although Elastic Beanstalk is very powerful, and can meet almost every prototype / MVP need, there is a learning curve and some setup involved. Don't use Elastic Beanstalk if you are not comfortable with some configuration from the command line and YAML configuration / dependency debugging in case there are deploy errors.

 **ALSO**, every service in AWS can be incredibly dangerous from a security standpoint, as unlimited access keys that get leaked have a nasty habit of being used to spin up thousands of spam bots that get charged to your account (Reference on how easy it is to "scrape" public GitHub repositories for leaked keys: https://github.com/search?utf8=%E2%9C%93&q=awsSecretKey%3D&type=Code&ref=searchresults). So, don't use Elastic Beanstalk if you are unwilling to learn about the IAM service and how to limit keys appropriately with inline policies, as well as making sure they never become available to the public.

Finally, Elastic Beanstalk is not Heroku. In general, I fully believe that Heroku is an easier service to get started with, and it's addon marketplace let's you outsource common necessary services in seconds. That being said, there are drawbacks in Heroku you can read about [[here|Heroku]] (mostly price, the free developer tier is easy to get started with but not usable beyond like 10 users).