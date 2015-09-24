## Introduction
Tapas Rails runs on [Phusion Passenger](phusionpassenger.com) behind [Apache HTTPD Server](http://httpd.apache.org/), both on plattr and on the current staging/production server.  This document covers basic server management and the specifics of each environment with the hope that novice users will be able to perform basic upkeep while they deepen their understanding.  

## Important Reading
* [Passenger on Apache configuration reference](https://www.phusionpassenger.com/library/config/apache/reference/)
* [How to install (or upgrade) Passenger as a gem](https://www.phusionpassenger.com/library/install/apache/install/oss/rubygems_rvm/)

## Passenger Installation and Upgrade
Passenger is installed as a gem in the tapas_rails bundle both on plattr and on the development server.  The steps for upgrading to a new version of Passenger are as follows: 

1. Update the version number of the Passenger gem in tapas_rails/Gemfile (see the file itself for how to do this) to the desired new version on plattr.  After doing this, run `bundle install`.   
2. From the tapas_rails/ directory, run the command `passenger-install-apache2-module`, which will kick off an interactive update process.  Follow the steps that this process recommends.  Be careful when copying and pasting into httpd.conf at the end; only replace the configuration that needs replacing.  Do not eliminate the additional Passenger config in that file.  
3. Confirm that things still appear to be working by restarting the httpd server (`sudo service httpd restart`) and doing some manual acceptance testing from Drupal.  If everything is as it should be the sites should continue to work together without failure. 
4. Deploy the app to tapasdev.neu.edu.  This will be documented in its own guide later, but the command needed to do this is `bundle exec cap production deploy`, executed from the tapas_rails directory.  
5. Follow step 2 again, _making sure that you copy and paste carefully and do not clobber any additional, custom Passenger configuration present in /etc/httpd/conf/httpd.conf_.  
6. Because uptime matters on the production server, you should not load your changes by restarting the entire Apache Server.  Rather, you should run `bundle exec passenger-config restart-app` (detailed below) from the /home/tapas\_rails/tapas\_rails/current directory.  This should either report that no passenger app instances are running or that they have been restarted - in either case you are now in the clear.

## Passenger Configuration

Configuration of Passenger itself lives in `/etc/httpd/conf/httpd.conf`.  Subdomain 'configuration' lives in /etc/hosts.  

### Plattr

#### /etc/httpd/conf/httpd.conf 

The server config here is the stuff that `passenger-install-apache2-module` has you copy + paste in at the end of the build script plus a few minor modifications, which are listed below: 

* Note that the vhost running Rails is only listening on port 8080.  
* Note the use of the `RackEnv` variable to serve the application in development mode.  If you want to start Passenger in a different environment for whatever reason you need to edit this line and restart the Apache server.
* Note the `PassengerEnabled off` setting in the Drupal VirtualHost block.  Without this Passenger would attempt to handle serving requests to Drupal, which wouldn't work.

#### /etc/hosts

On plattr, both Drupal and Rails are served out of subdomains.  This necessitates edits to /etc/hosts **both within the VM and on the host machine**.  The additional line should look like this in each location: 

`127.0.0.1 rails_api.localhost drupal.localhost` 

### Tapasdev.neu.edu

#### /etc/httpd/conf/httpd.conf

* Note that `RackEnv` is here set to production. 
* Note the use of `PassengerMinInstances` and `PassengerPreStart`.  Together these should ensure that one instance of the app is always running.  Without this, the first request to the API after an extended period of inactivity would have to start the app, which takes a few seconds.  

#### /etc/hosts

As is the case on plattr, tapas\_rails runs out of a subdomain on the production server.  If you wish to access it from your local machine (perhaps to do some ad hoc testing with cURL), you will need to add the following line to your _local_ /etc/hosts file: 

` 155.33.22.243 rails_api.tapasdev.neu.edu` 

The same line occurs in the /etc/hosts file on tapasdev, which is what allows Drupal to send requests to the rails api.  

## Helpful Passenger Commands 

#### bundle exec && rvmsudo 

These are not passenger specific commands, but they are important to understand.  

`bundle exec` runs a given command in the context of the _bundle_ (gems installed by your Gemfile) detected in the current directory.  On the tapasdev server, you must prepend all passenger specific commands with this one.  Otherwise, passenger will not be loaded into the command context and the command will not be found.  You can read more about bundle exec [here](http://bundler.io/man/bundle-exec.1.html). 

`rvmsudo` invokes sudo and passes through the environment set up by RVM (ruby version manager).  If you must do something passenger-related with superuser permissions, you must use `rvmsudo` and not `sudo`.  

#### passenger vs. passenger-config

**You should not have to use `bundle exec passenger start/stop/status ever`**.  That command assumes that you are running Passenger in standalone mode.  We are running Passenger as a Apache module, and all commands for working with passenger when it's installed this way live under `passenger-config`.  

#### passenger-config

Running passenger-config without additional options will show you the full list of commands available to you.  I'll cover a few of the common ones you'll need below, but keep in mind that you should look here if something you want isn't covered.  

#### passenger-config restart-app 

Restarts the passenger application, useful when you want to see a config change that wouldn't otherwise get picked up or just need to make sure that everything is in a clean state.  If no passenger apps are currently running this will report that no instances are available.  Otherwise, it will provide a list of apps and ask you to select which one you would like to restart.  To skip this, provide the path to the tapas_rails root directory as an additional argument to the command. 

#### passenger-config  validate-install 

If you make changes to Apache or Passenger and want to make sure that things are at a basic level still working, you can run this command to automatically execute simple checks against both.  Like the restart-app command, this command provides an interactive menu. 

#### passenger-config list-instances

Displays are running instances of Phusion Passenger.  Note that this has nothing to do with whether or not your app is currently loaded.  It is just showing you whether or not the passenger instance that should be running as part of Apache is currently up.  