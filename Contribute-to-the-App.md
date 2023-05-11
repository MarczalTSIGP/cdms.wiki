We hope you are interested in contributing to **CDMS project**.    
We are waiting for you!

**Note:** If you're a student from DW5, and you github account is setup as contribute on [cdms contributor page](https://github.com/MarczalTSIGP/cdms/graphs/contributors), after the [Instalation Guide](https://github.com/lucasgeron/cdms/wiki/Installation-Guide) you can go ahead to step [Developing your Contribution](https://github.com/lucasgeron/cdms/wiki/Contribute-to-the-App#developing-your-contribution), otherwhise, you must setup your own repository to contribute to the app, and finish you environment setup as discribled on instilation guide.


## Setup your repository

Follow the next step only if your github account aren't set up as authorized contributor page. 

### 1. Fork

Visit [github.com/MarczalTSIGP/cdms](https://github.com/MarczalTSIGP/cdms) and fork it.

### 2. Cloning your fork

Visit **your github profile** and find the **cmds repository**, than, clone the project in a folder of your preference to start developing:

If you have ssh set up with git, to clone the cdms project run:

    $ git@github.com:YouUser/cdms.git

otherwise

    $ git clone https://github.com/yourUser/cmds.git

### 4. Enter in your fork

    $ cd cdms
    

### 5. Adding reference to main CDMS repository

    $ git remote add upstream https://github.com/MarczalTSIGP/cdms.git
    

### 6. Show all repositories in your git instance with this command:

    $ git remote -v

Result will show remotes like this:

    origin	git@github.com:yourUser/cdms.git (fetch)
    origin	git@github.com:yourUser/cdms.git (push)
    upstream	git@github.com:MarczalTSIGP/cdms.git (fetch)
    upstream	git@github.com:MarczalTSIGP/cdms.git (push)

Where:

 - The **origin** is your fork. So, you have read and write access on this remote.   
 - The **upstream** is the reference to main CDMS repository. So, you only have read access on this remote.

### 7.  Finish the application setup

Finish you application environments setup following the steps from [Instalattion Guide - Build the Containers](https://github.com/lucasgeron/cdms/wiki/Installation-Guide#5-build-the-containers) 

Once your application is running, you're ready to contribute to the project.

## Developing your contribution

### 1. Go to the master branch

    $ git checkout master

### 2. Update the origin and upstream repositories

    $ git pull upstream master && git push origin master

### 3. Create a branch to develop your contributions.

Define a name that reminds what you are developing using the recomendations of [Commom Commits]().

    $ git checkout -b issue_number/type/issue_description
    
### 4. Develop your code

Develop what your branch propose and don't forget to write the tests about what will you implement.


### 5. Start the Tests Container

**Note:** Make sure docker is running on your computer and your terminal is open at the cdms project folder.

	docker compose up tests -d 

### 6. Run code quality

To check full details about code quality, visit [Tips and Hints # Check the Code Quality](https://github.com/lucasgeron/cdms/wiki/Tips-and-Hints#check-the-code-quality)

  	 $ docker compose run --rm web bundle exec rubocop && docker compose run --rm web yarn run lint && docker compose run --rm web bundle exec brakeman --ignore-config config/brakeman.ignore && docker compose run --rm web bundle exec rubycritic --format console


### 7. Run the tests

To check full details about tests, visit [Tips and Hints # Run Tests](https://github.com/lucasgeron/cdms/wiki/Tips-and-Hints#2-run-tests)

**Note:** Is required to **tests** and **selenium** containers be up and running on docker.     
**Hint:** You can run `docker compose up -d` to start all cdms containers.

    $ docker compose run --rm tests bundle exec rails test && docker compose exec tests bundle exec rails test:system

All tests should be green and passing before you send a pull request.

## Sending Pull Request

Pull Request (PR) is used after developing to send a request to add contribution in the main repository. 


### 1. Add all changes

    $ git add .
    

### 2. Commit and set message to define what was done

    $ git commit -m "message"
    

### 3. Update your local repository from upstream and send to fork

    $ git checkout master
    $ git pull upstream master
    $ git push origin master


### 4. Rebase your branch

    $ git checkout your-branch
    $ git rebase master
    

### 5. Send your contribution to your repository

    $ git push -u origin your-branch
    

### 6. Compare & pull request button

  Once you push the changes to your repository, the Compare & pull request button will appear in GitHub. Click on it.
  

### 7. Open a pull request

Open a pull request by clicking the Create pull request button. This allows the repo's maintainers to review your contribution. From here, they can merge it if it is good, or they may ask you to make some changes.


## To contribute to the Wiki

If you have interesting to contribute for the Wiki of this project, please access [Contribute to the Wiki](https://github.com/lucasgeron/cdms/wiki/Contribute-to-the-Wiki).