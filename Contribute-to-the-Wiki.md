We're glad that you are interested in contributing to **CDMS Wiki** project.


### 1. Fork the project

The first step is fork the CDMS project as described in [Setup your repository](https://github.com/MarczalTSIGP/cdms/wiki/Contribute-to-the-App#setup-your-repository).


### 2. Cloning The Wiki

Once your forked repository is set up, run the command bellow to clone **CDMS Wiki project** 

	$ git clone https://github.com/YouUser/cdms.wiki.git

**Note:** ssh will not work as expected. You must use clone the repo by https.  

### 3. Access the wiki folder

Access the Wiki folder:

	$ cd cdms.wiki    

    
### 4. Develop your Wiki

**Note:** Github Wiki not support branches. You must work on master branch.

Develop your Wiki pages and updates as you want.


#### About Link References

It's important to keep in mind that this wiki will be hosted on MarczalTSIGP/cdms, so when you create a new page or update a document with a related link in the wiki, you should reference the correct path to the project, even if it hasn't been created yet.


### 5. Add all changes

    $ git add .
    

### 6. Commit and set message to define what was done

    $ git commit -m "message"
    
    
### 7. Submit changes to your forked CDMS Repositoty

  $ git push -u origin master

Now, your forked wiki repository should be updated with your contribution.

### 8. Submit changes to CDMS Repository

When you're ready to submit, you need to open an issue [CDMS Issues](https://github.com/MarczalTSIGP/cdms/issues) and provide the following:

- Link to your repository.
- Description to the change you've done.

That's all. Soon, the maintainers of the project or some student of DW5 will review you request and include your code if he's been aproved. 


## How to update Wiki (for Maintainers)

**Note:** The steps described below will only work as expected if your GitHub account is set up as a CDMS Contributor.

### 1. Clone the updated repo

On a directory of your preference, clone the updated wiki

	$ git clone updated_wiki_url
    

### 2. Adding reference to main CDMS repository

    $ git remote add upstream https://github.com/MarczalTSIGP/cdms.wiki.git
    

### 3. Show all repositories in your git instance with this command:

    $ git remote -v

Result will show remotes like this:

    origin	 https://github.com/yourUser/test.wiki.git  (fetch)
    origin	 https://github.com/yourUser/test.wiki.git  (push)
    upstream	 https://github.com/MarczalTSIGP/test.wiki.git (fetch)
    upstream	 https://github.com/MarczalTSIGP/test.wiki.git  (push)


### 4. Go to the master branch

    $ git checkout master
    

### 5. Update the origin and upstream repositories

    $ git pull upstream master && git push origin master
    

### 6. Send changes to CDMS Repository

**Note**: Review the wiki before pushing it. It's important to make sure that all updates are correct and relevant to the application. If everything is correct, run the command below. Otherwise, consider updating the wiki manually.

	$ git push upstream master
    

To confirm the updates, check the [CDMS Wiki](https://github.com/MarczalTSIGP/cdms/wiki) 


## To Tips and Hints

If you have interesting to improve you knowledge about this project, access [Tips and Hints](https://github.com/MarczalTSIGP/cdms/wiki/Tips-and-Hints).