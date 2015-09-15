## What is it?

Elastic Beanstalk is a great tool for service-managed deployments. Think of it like a Heroku for AWS. Elastic Beanstalk automatically detects your app type (NodeJS, RoR, Sinatra, PHP, etc.) and builds the necessary cloud-services to get it up in the web. It provides an easy web interface (and CLI tool) to manage your environment with actions including:

* Hot update environment variables
* View logs for deployment / run-time
* Statically set the number (and type) of EC2 instances serving your app
* Set dynamic EC2 instances that start-up on timed schedules or when load reaches a certain point
* Create multiple environments to place workers

## When do I use it?

Perhaps the best use-case for Elastic Beanstalk is when you move from the local development phase to the MVP phase and need to actually get live people to your site. It's _much_ cheaper than setting up Heroku to deal with regular traffic. I would definitely recommend Elastic Beanstalk over Heroku for beginning to direct traffic to your app, as with just a little more work you can save yourself a lot of $$$crilla over time.

Following up with the movement from development -> MVP, Elastic Beanstalk provides a great feature for giving yourself some cost-effective wiggle room to deal with large influxes of traffic: **auto-scaling**.  Auto-scaling in a nutshell is the ability to turn on more instances serving your app when necessary, and have them automatically turn off when they're not needed. You only get charged for the time at which these extra instances are running, and the actual auto-scaling manager is free! Auto-scaling comes in two forms:

* Time Based - you can define a set schedule at which extra instances turn on or off (ex: I know I get a ton of traffic early in the morning so I have instances automatically start at 6AM and shutdown at 10AM)
* Load Based - when server load reaches a certain tipping point, your environment will know to spin up a set number of emergency instances

**Note**: Instances do take time to start up. In general, I would set my Time Based instances to start 30 minutes before I know I will need them. This start up time also applies to Load Based instances, so take into account that if you respond to a high influx using Load Based auto-scaling, you are not really responding _immediately_ to it.

## Why shouldn't I use it?

Although Elastic Beanstalk is very powerful, and can meet almost every prototype / MVP need, there is a learning curve and some setup involved. Don't use Elastic Beanstalk if you are not comfortable with some configuration from the command line and YAML configuration / dependency debugging in case there are deploy errors.

Elastic Beanstalk is easy to use because it takes a lot of control out of your hands, or rather it does not cover every possible use case. It gives you access to the most common items that need to be tinkered with, most notably the auto-scaling of an app, but realize that if you need a very specific deployment procedure, Elastic Beanstalk may be cumbersome to work with.

Elastic Beanstalk is not Heroku. In general, I fully believe that Heroku is an easier service to get started with, and it's addon marketplace let's you outsource common necessary services in seconds. That being said, there are drawbacks in Heroku you can read about [[here|Heroku]] (mostly price, the free developer tier is easy to get started with but not usable beyond like 10 users).

Something I observed but have not confirmed: Elastic Beanstalk seems to eat up a lot of RAM on your instance during deployment. It may only take a few seconds to upload your zipped app code, but if something in the Elastic Beanstalk pipeline is choking up all the RAM on server restart, it can take a long time to actually finish successfully updating / deploying your new code. I had some luck with the temporary fix and taking down instances and just creating new ones to deploy to.

 **IMPORTANT:** every service in AWS can be incredibly dangerous from a security standpoint, as unlimited access keys that get leaked have a nasty habit of being used to spin up thousands of spam bots that get charged to your account (Reference on how easy it is to "scrape" public GitHub repositories for leaked keys: https://github.com/search?utf8=%E2%9C%93&q=awsSecretKey%3D&type=Code&ref=searchresults). So, don't use Elastic Beanstalk if you are unwilling to learn about the IAM service and how to limit keys appropriately with inline policies, as well as making sure they never become available to the public.