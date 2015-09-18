Related: [[Elastic Beanstalk|AWS Elastic Beanstalk]]

## What is it?

Like Elastic Beanstalk, OpsWorks is an AWS tool for service-managed deployments. It's a bit more complex and has a higher learning curve, but gives you more control and specification in setting up the servers in your stack's layers. This is done by allowing you to attach Chef recipes to different _hooks_ in the server deployment life-cycle (http://docs.aws.amazon.com/opsworks/latest/userguide/workingcookbook-extend-hooks.html). OpsWorks also gives you an easy to use interface for setting up auto-scaling.

## Why OpsWorks over Elastic Beanstalk?

The trade-offs between OpsWorks and EB are control vs. ease of use. Elastic Beanstalk is not much different than Heroku in getting set up and deploying, but at the cost of sacrificing some specification in your stack. On the other hand, OpsWorks gives you about as much control as you can have outside of manually writing your own scripts that directly communicate with the machines in your stack.

OpsWorks also provides a GUI that is more reflective of how you organize large deployments. The full app is referred to as the "Stack", which consists of "Layers". On the other hand, EB has an "App" with "Environments". Although you may not be concerned with terminology, it is very important each Layer can be customized far more heavily than an EB Environment.

## Layers

Each Layer in your stack represents an isolated component. A typical Stack can include the following Layers:

* Load Balancer
* Web App / API servers
* Background Worker servers
  * Can be further segmented into specific background worker layers (Email, Integrity, ImageMagick, etc.)
* Database servers
* Cache / Session storage servers

When creating a Layer, OpsWorks provides you with some easy-to-use presets (Ruby, Node, PHP, Redis, etc.). You can also choose a custom Layer, which is blank upon creation. What the presets offer you is a collection of Chef recipes set to the appropriate deploy hooks and operating system packages that create a fully functioning environment based on your selection.

**Example:** Creating a new Layer and selecting Ruby on Rails App Server as the type sets up Chef recipes to ensure Ruby is installed on the operating system, Apache2 and Passenger are booted up to run your app code, and Rails gem is downloaded, and bundle pre-deploy actions are run.

You can also easily add software not in the normal RoR Chef setup via DEB or RPM linux package managers. All you need to do is add the package name under OS Packages in the Layer settings.

**Example:** Adding "nodejs" and "imagemagick" into OS Packages will automatically find and install the packages at the root level. Easy peasy!

Even if there isn't a magic DEB package out there, you can use/write custom Chef recipes, which communicate with your instances directly and can be used for specifying configuration or downloading dependencies.

**Example**, the following Chef recipe is run on "Deploy" for a RoR app and exposes OpsWorks Layer environment variables to an accessible location in the app code and runs a background worker daemon on identified instance names:

```ruby
# add ENV vars to "/srv/www/{appname}/shared"
require 'chef/log'

log "begin se-custom-deploy" do
	level :info
	message "se-custom-deploy: Begin Custom Recipe se-custom-deploy..."
end

log "se-custom-deploy app.env" do
	level :info
	message "se-custom-deploy: cp ENV to /srv/www/startengine/shared/app.env"
end

node[:deploy].each do |app, deploy|

	application_environment_file do
	    user deploy[:user]
	    group deploy[:group]
	    path ::File.join(deploy[:deploy_to], "shared")
	    environment_variables deploy[:environment_variables]
	end

end

log "se-custom-deploy delayed_job" do
	level :info
	message "se-custom-deploy: Looking for instance with hostname containing '-background'..."
end

if node[:opsworks][:instance][:hostname].include? "-background"
	
	log "se-custom-deploy delayed_job instance found" do
		level :info
		message "se-custom-deploy: Found instance #{node[:opsworks][:instance][:hostname]}"
	end

	node[:deploy].each do |app, deploy|
		bash 'delayed_job_restart' do
			cwd "#{deploy[:deploy_to]}/current"
			user 'deploy'
			code 'source /srv/www/startengine/shared/app.env; RAILS_ENV=production bin/delayed_job restart'
		end
	end
end

log "end se-custom-deploy" do
	level :info
	message "se-custom-deploy: End Custom Recipe se-custom-deploy =D"
end
```