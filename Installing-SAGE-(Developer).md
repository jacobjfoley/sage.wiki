## Requirements
SAGE requires three things to be in place for SAGE to work on your web server.

* The SAGE Source Code
* Configured Environment Variables
* An Up-To-Date Database

## Source Code
SAGE can be run on your local machine (Linux recommended) or in the cloud using a provider such as Heroku.

SAGE's dependencies are listed in the Gemfile. You will need Ruby to begin with, and can then run `bundle install` to install all the gems. ImageMagick may also need to be installed on your system.

To deploy on your local machine, get a copy of the source code and start a web server in a terminal tab using `rails s`. You will also need a worker, created via `rake jobs:work` in another terminal tab.

SAGE is generally deployed in production using Heroku. If you've forked the Github repo and connected it to your Heroku app, ensure that you have a web and worker process.

## Configured Environment Variables

SAGE ties in to several external services. You'll need to register for accounts on Amazon S3 Web Storage and Google Developers (for Drive access). From these, you will need the following environment variables to be configured (e.g. in your .bash_profile file):

* export S3_BUCKET=sage-une
* export AWS_REGION=ap-southeast-2
* export AWS_ACCESS_KEY_ID=[KEY]
* export AWS_SECRET_ACCESS_KEY=[KEY]
* export GOOGLE_API_KEY=[KEY]
* export GOOGLE_CLIENT_ID=[ID]
* export GOOGLE_CLIENT_SECRET=[KEY]
* export GOOGLE_REDIRECT_URI=[https://YOUR-APP.herokuapp.com/receive_oauth2]

Note that the Google Drive import feature is, due to the redirect URL, much easier to use on Heroku than locally.

## Up-To-Date Database

Run `rake db:create; rake db:migrate` in a terminal tab to create and migrate your database to the most recent version. You can use any database service (e.g. PostgreSQL), and appropriate configurations should be made in your database.yml file depending on your setup.