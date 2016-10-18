For development purposes, SAGE can be run on your local machine using Vagrant, which allows a virtual machine to be created and provisioned using the Vagrantfile included with the SAGE source code. Once Vagrant is installed on your computer, open a terminal in the SAGE directory and type `vagrant up` to begin the setup process. This can take several minutes, and will also create a local database for you to use in the virtual machine. Using `vagrant ssh` will allow you to access the machine, `vagrant stop` will stop the machine, and `vagrant destroy` will remove the machine entirely. 

SAGE ties in to several external services. You'll need to register for accounts on Amazon (for S3 Web Storage) and Google Developer consoles (for Drive access). From these, you will need the following environment variables to be configured (e.g. in your .bash_profile file):

* export S3_BUCKET=sage-une
* export AWS_REGION=ap-southeast-2
* export AWS_ACCESS_KEY_ID=[KEY]
* export AWS_SECRET_ACCESS_KEY=[KEY]
* export GOOGLE_API_KEY=[KEY]
* export GOOGLE_CLIENT_ID=[ID]
* export GOOGLE_CLIENT_SECRET=[KEY]
* export GOOGLE_REDIRECT_URI=[https://YOUR-APP.herokuapp.com/receive_oauth2]

Note that the Google Drive import feature is, due to the redirect URL, much easier to use on a web-accessible server than locally.

To run SAGE, first ssh into the virtual machine and configure the required environment variables, then start a web server in a terminal tab on the virtual machine using `rails s -b 0.0.0.0`. You will also need a worker to process jobs such as generating thumbnails for objects, which can be created via `rake jobs:work` in another terminal tab on the virtual machine. SAGE can then be accessed by navigating to http://localhost:3000 on your host machine.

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

`git clone http://www.github.com/jacobjfoley/sage`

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