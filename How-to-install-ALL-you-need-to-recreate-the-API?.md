We are using Linux to develop and test (Ubuntu Desktop 16.04 LTS) and deploy (Ubuntu Server 16.04 LTS). You can also use a VM with this distro to replicate the process of deploying the API.

The software we need are:
* mongoDB (as database),
* nodeJS (as runtime environment),
* npm (as node package manager) and
* express (as middleware).

The steps to install mongoDB are (remind we are using Ubuntu as OS):
* Adding the key for mongoDB:

> sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927

* Creating the list file for mongoDB:

> echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list

* Updating the package list of Ubuntu:

> sudo apt-get update

* Installing mongoDB:

> sudo apt-get install -y mongodb-org

* Creating and editing a configuration file named mongodb.service in the /etc/systemd/system directory using nano (or your favorite text editor):

> sudo nano /etc/systemd/system/mongodb.service

* Adding the actions for the service:

> Unit]

> Description=High-performance, schema-free document-oriented database

> After=network.target

> [Service]

> User=mongodb

> ExecStart=/usr/bin/mongod --quiet --config /etc/mongod.conf

> [Install]

> WantedBy=multi-user.target

Save and close the service configuration file.

* Starting the service:

> sudo systemctl start mongodb

* Checking the service:

> sudo systemctl status mongodb

* Enabling to automatically start MongoDB when the system boots:

> sudo systemctl enable mongodb

We have now mongoDB in our system!

***
Next, we need to install nodeJS (and node):

> sudo apt-get install nodejs

> sudo apt-get install nodejs-legacy

Right now we have node & nodeJS installed!

***
Next, we need to install npm:

> sudo apt-get install npm

It is probably that you will need, also (right now no, but when you will try to install the dependences you will need), a Kerberos (development libraries) package:

> sudo apt-get install libkrb5-dev
***
We need to install the last software, express:

> sudo apt-get install node-express-generator

That's all! We have now all the development environment.

***

Continuing, you will need to create a folder to put all the files you can download/clone from this repository.

In the shell, access that folder (must be a file: package.json), and type:

> npm install

With this command we are invoking all the packages needed to run our API.