We're glad that you are interested in contributing to **CDMS** project.    

**Note:** If you're a student from DW5, and you GitHub account is setup as contribute on [cdms contributor page](https://github.com/MarczalTSIGP/cdms/graphs/contributors), after following  the [Instalation Guide](https://github.com/MarczalTSIGP/cdms/wiki/Installation-Guide) you can proceed to the [Developing your Contribution](https://github.com/MarczalTSIGP/cdms/wiki/Contribute-to-the-App#developing-your-contribution) section, otherwhise, you must set up your own forked repository and complete you environment setup as described in the installation guide.


## Setup your repository

**Note:** Follow this section only if your GitHub account aren't set up as authorized contributor, otherwise, jump to [Developing your Contribution](https://github.com/MarczalTSIGP/cdms/wiki/Contribute-to-the-App#developing-your-contribution) section. 

### 1. Fork CDMS repository

Visit [github.com/MarczalTSIGP/cdms](https://github.com/MarczalTSIGP/cdms) and fork it.

### 2. Cloning your fork

Visit your GitHub profile and find the **cmds repository**, then, clone the project into a folder of your preference to begin developing.

If you have ssh set up with git, run the following command to clone the CDMS project:

    $ git clone git@github.com:YouUser/cdms.git

otherwise

    $ git clone https://github.com/yourUser/cmds.git

### 3. Enter in your fork

    $ cd cdms
    

### 4. Adding reference to CDMS

Adding reference to main CDMS repository

    $ git remote add upstream https://github.com/MarczalTSIGP/cdms.git
    

### 5. Check remotes

Show all repositories in your git instance with this command:

    $ git remote -v

Result will show remotes like this:

    origin	git@github.com:yourUser/cdms.git (fetch)
    origin	git@github.com:yourUser/cdms.git (push)
    upstream	git@github.com:MarczalTSIGP/cdms.git (fetch)
    upstream	git@github.com:MarczalTSIGP/cdms.git (push)

Where:

 - The **origin** is your fork. You have read and write access to this remote.
 - The **upstream** is the reference to main CDMS repository. You only have read access on this remote.

### 6.  Finish the application setup

Finish your application environment setup by following the steps in the [Instalattion Guide - Build the Containers](https://github.com/MarczalTSIGP/cdms/wiki/Installation-Guide#5-build-the-containers) 

Once your application is up and running, you are ready to contribute to the project.


## Developing your contribution


### 1. Go to the master branch

    $ git checkout master

### 2. Update the repositories

Update the origin and upstream repositories

    $ git pull upstream master && git push origin master
    
### 3. Specify your contribution

Visit the [CDMS Issues](https://github.com/MarczalTSIGP/cdms/issues
), than, choose a task from backlog or create a new one for whats you intent to contribute.

- The title of the issue should be used as `issue_description`
- The number of the issue should be used as `issue_number`

### 4. Create a develop branch 

Choose the appropriate `type` for your contribution and create a new branch following the [Best practices for Developing](https://github.com/MarczalTSIGP/cdms/wiki/Tips-and-Hints#best-practices-for-developing) guidelines.


    $ git checkout -b issue_number/type/issue_description
    
    
### 5. Develop your code


As you work on your branch, keep in mind that your GitHub account will be linked to your code. So, take the time to carefully develop your task and ensure that everything is working as expected before submitting your code to the CDMS repository.

It's important to remember that your code will be reviewed by other developers, so it's crucial that it is clean and well-organized. 

**To send you contribution, you must write tests for the code you developed.**

## Test your Code

To test your code before submit it, follow the steps described below

### 1. Start the Tests Container

**Note:** Make sure Docker is running on your computer, and your terminal is open at the cdms project folder.

	docker compose up tests -d 

### 2. Run code quality


  	 $ docker compose run --rm web bundle exec rubocop && docker compose run --rm web yarn run lint && docker compose run --rm web bundle exec brakeman --ignore-config config/brakeman.ignore && docker compose run --rm web bundle exec rubycritic --format console

For more details about **code quality**, please visit [Tips and Hints - Check the Code Quality](https://github.com/MarczalTSIGP/cdms/wiki/Tips-and-Hints#check-the-code-quality)


### 3. Run the tests

**Note:** The container's **`tests`** and **`selenium`** must be up and running on Docker.

To start the **selenium container**, run the following command:

	$ docker compose up selenium -d

**Hint:** You can run `docker compose up -d` to start all cdms containers at once.

Then, to run all the tests, run the command line below:

    $ docker compose run --rm tests bundle exec rails test && docker compose exec tests bundle exec rails test:system


For more details about **running tests**, please visit [Tips and Hints - Run Tests](https://github.com/MarczalTSIGP/cdms/wiki/Tips-and-Hints#2-run-tests)

**Make sure that all tests pass before submitting your contribution via pull request.**

## Sending Pull Request

Pull Request (PR) is used after developing to send a request to add contribution in the main repository. 


### 1. Add all changes

    $ git add .
    

### 2. Commit your code

Commit your code and set message to define what was done through the command

    $ git commit -m "message"
    

### 3. Update your repository 

Update your local repository from upstream and push the changes to your fork

    $ git checkout master
    $ git pull upstream master
    $ git push origin master


### 4. Rebase your branch

Rebase your branch to avoid conflicts

    $ git checkout your-branch
    $ git rebase master
    

### 5. Push your contribution

Send your contribution to your repository

    $ git push -u origin your-branch
    

### 6. Compare & pull request 

  After pushing your changes to your repository, the **Compare & Pull Request** button will appear in GitHub.    
  Click on it.
  

### 7. Open a pull request

Open a pull request by clicking the **Create pull request** button. Your contribution will be reviewed by repo's maintainers and if accepted, it will be merged into the main repository. 

As a best practice, it's recommended that you write a brief description of what you did and include your thoughts and considerations on the code you developed. This helps reviewers understand your changes and ensures that the code is consistent with the project's goals and standards.


## To contribute to the Wiki

If you have interesting to contribute for the Wiki of this project, please access [Contribute to the Wiki](https://github.com/MarczalTSIGP/cdms/wiki/Contribute-to-the-Wiki).