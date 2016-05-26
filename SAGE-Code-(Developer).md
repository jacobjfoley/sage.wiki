## Installation Overview
SAGE requires three things to be in place for SAGE to work on your web server.

* The SAGE Source Code
* Configured Environment Variables
* An Up-To-Date Database

### Source Code
SAGE can be run on your local machine (Linux recommended) or in the cloud using a provider such as Heroku.

SAGE's dependencies are listed in the Gemfile. You will need Ruby to begin with, and can then run `bundle install` to install all the gems. ImageMagick may also need to be installed on your system.

To deploy on your local machine, get a copy of the source code and start a web server in a terminal tab using `rails s`. You will also need a worker, created via `rake jobs:work` in another terminal tab.

SAGE is generally deployed in production using Heroku. If you've forked the Github repo and connected it to your Heroku app, ensure that you have a web and worker process.

### Configured Environment Variables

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

### Up-To-Date Database

Run `rake db:create; rake db:migrate` in a terminal tab to create and migrate your database to the most recent version. You can use any database service (e.g. PostgreSQL), and appropriate configurations should be made in your database.yml file depending on your setup.

## Installation in Depth

For a brand-new Fedora 23 virtual machine, the following steps can be followed to get SAGE up and running. This assumes you will need a database (PostgreSQL), to install Ruby on Rails, and to download and configure SAGE. It also assumes you are using a user account named 'sage' on your virtual machine.

### PostgreSQL
Firstly, we need to get our PostgreSQL database ready.

Install the PostgreSQL client, server and development files.

`sudo dnf install postgresql-server postgresql-devel`

Set PostgreSQL to automatically start.

`sudo systemctl enable postgresql`

Initialise a new PostgreSQL database.

`sudo postgresql-setup initdb`

Start the PostgreSQL service.

`sudo systemctl start postgresql`

Create roles.

`su`

`su - postgres -c psql`

`create role sage createdb login;`



### Ruby on Rails
Now that we have our database prepared, we need to get Ruby on Rails up and running. This will involve installing Ruby, the Rails gem, and a number of dependencies for installing gems.

Before we can use Rails, we install Ruby and some dependencies. 

`sudo dnf install ruby ruby-devel rpm-build sqlite-devel nodejs gcc-c++`

Next, we install Rails.

`gem install rails`

You can test that everything is working by doing:

`mkdir Apps`

`cd Apps`

`rails new app`

`cd app`

`rails s`

### Install SAGE
We're now ready to download and set up SAGE.

Fetch SAGE using Git.

`git clone http://www.github.com/thaumajig/sage`

You may also wish to configure Git if you haven't already.

`git config --global user.name="FIRSTNAME LASTNAME"`
`git config --global user.email="EMAIL@EXAMPLE.COM"`

Install dependencies for SAGE.

`sudo dnf install ImageMagick-devel zlib-devel`

We then install the gems used by SAGE.

`cd sage`

`bundle install`

If your user account is not called "sage", configure your database's pg_hba.conf file, which probably lives in /var/lib/pgsql/data/ if you're using the default location (e.g. change permissions to trust -- or find a better method).

Create the SAGE databases.

`rake db:setup`

Configure your local environment variables (e.g. in your .bash_profile) as per requirements:

`export S3_BUCKET=sage-une`

`export AWS_REGION=ap-southeast-2`

`export AWS_ACCESS_KEY_ID=[KEY]`

`export AWS_SECRET_ACCESS_KEY=[KEY]`

`export GOOGLE_API_KEY=[KEY]`

`export GOOGLE_CLIENT_ID=[ID]`

`export GOOGLE_CLIENT_SECRET=[KEY]`

`export GOOGLE_REDIRECT_URI=[https://YOUR-APP.herokuapp.com/receive_oauth2]`

Test that everything works.

`rails s`