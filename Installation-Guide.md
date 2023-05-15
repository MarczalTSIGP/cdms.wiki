This guide will help you configure and run cdms locally on your computer.


### 1. Requirements

Firstly install the following applications:

* [Docker Engine](https://docs.docker.com/engine/install/)
* [Docker Compose](https://docs.docker.com/compose/install/)

**Note:** Commands started with $ are executed on terminal without super user (sudo).

### 2. Create workspace folder:
Use the commands below to create and access the new folder:

    $ mkdir workspace
    $ cd workspace

### 3. Clone the project

**Note:** If you intend to contribute to this project, consider follow [Setup your Repository](https://github.com/MarczalTSIGP/cdms/wiki/Contribute-to-the-App#setup-your-repository) guide. If your intent is just run the application, follow the steps below.

If you have ssh set up with git, to clone the cdms project run:

    $ git@github.com:MarczalTSIGP/cdms.git
    
otherwise    

    $ git clone git@github.com:MarczalTSIGP/cdms.git
    

### 4. Access the project folder
Access the cdms folder:

    $ cd cdms

### 5. Build the containers

If you are on **Mac OS** or **WLS2**:

    $ docker build .
    
If you are on **Linux**:

    $ docker build --build-arg USER_ID=$(id -u) --build-arg GROUP_ID=$(id -g) .
    
**Note:** It ensures that the user who builds the container has the same user and group IDs as the user who is building the image. 

    

### 6. Setup env variables

Create a file **"application.yml"** using the example **"application.yml.example"**:

    $ cp config/application.yml.example config/application.yml

If necessary, change **username**, **password** and **host**.     
By default, it will work with no changes.


### 7. Setup mailer

In this project is used the [mailtrap.io](https://mailtrap.io/) to send emails.   
In **"application.yml"** is necessary setup your `username` and `password` with your personal mailtrap account data.

	mailer.from: 'email@email.com'
	mailer.smtp: 'smtp.mailtrap.io'
	mailer.smtp.port: '2525'
	mailer.smtp.domain: 'smtp.mailtrap.io'
	mailer.smtp.username: 'username'
	mailer.smtp.password: 'password'
	mailer.smtp.authentication: 'cram_md5'
    

### 8. Install dependencies 

**Ruby Gems:** To download and install ruby gems dependencies run:

    $ docker compose run --rm web bundle install

**Yarn:** To download and install node dependencies run:

    $ docker compose run --rm web yarn install
    

### 9. Create database

To create the **cdms database** run:

    $ docker compose run --rm web bundle exec rails db:create
    
### 10. Run Migrations

To create the tables schema on cdms database run: 

    $ docker compose run --rm web bundle exec rails db:migrate
    
### 11. Run Seed

To populate the application with required and defaults values:

    $ docker compose run --rm web bundle exec rails db:seed


### 10. Up the container web

    $ docker compose up -d web
    

### 11. Access the application

In your browser access **localhost** through the port **:3000**

* [http://localhost:3000](http://localhost:3000) 



### 12. Login in the application

To finish this installation guide, perform a login on the application using the following credentials:

> **username:** _admin@utfpr.edu.br_   
**password:** _123456_



### Before start developing

To improve your knowledge about the application we strongly recommend you to read the [Tips and Hints](https://github.com/MarczalTSIGP/cdms/wiki/Tips-and-Hints). 


# To contribute

If you are interest to contribute for this project, please access [Contribute to the App](https://github.com/MarczalTSIGP/cdms/wiki/2.-Contribute-to-the-app).