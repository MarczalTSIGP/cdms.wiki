We hope you are interested in contributing to **Wiki CDMS project**.    
We are waiting for you!

### 1. Fork the project

The first step is to fork the project as describled on [Contribute to the App # Setup your repository](https://github.com/lucasgeron/cdms/wiki/Contribute-to-the-App#setup-your-repository).



### 2. Cloning The Wiki

Run the command bellow to clone the **your cdms wiki project** 

If you have ssh set up with git, to clone the cdms project run:

$ git@github.com:YouUser/cdms.wiki.git

otherwise

$ git clone https://github.com/YouUser/cdms.wiki.git


### 3. Access the wiki folder

Access the Wiki folder:

$ cd cdms.wiki    

### 5. Adding reference to main CDMS repository

    $ git remote add upstream https://github.com/lucasgeron/cdms.wiki.git
    

### 6. Show all repositories in your git instance with this command:

    $ git remote -v

Result will show remotes like this:

    origin	git@github.com:yourUser/cdms.wiki.git (fetch)
    origin	git@github.com:yourUser/cdms.wiki.git (push)
    upstream	git@github.com:lucasgeron/cdms.wiki.git (fetch)
    upstream	git@github.com:lucasgeron/cdms.wiki.git (push)

Where:

 - The **origin** is your fork. So, you have read and write access on this remote.   
 - The **upstream** is the reference to main CDMS repository. So, you only have read access on this remote.


### 7. Go to the master branch

    $ git checkout master

### 8. Update the origin and upstream repositories

    $ git pull upstream master && git push origin master

    
### 9. Develop your code

**Note:** Github Wiki not support branches. You must work on main branch.

Develop your Wiki pages and updates as you want.


### 10. Add all changes

    $ git add .
    

### 11. Commit and set message to define what was done

    $ git commit -m "message"
    
    

### 12. Submit changes to the CDMS Repositoty

When you're ready to submit, you need to open an issue [cdms issues page](https://github.com/MarczalTSIGP/cdms/issues) and provide the following:

Link to your repository.
Description to the change you've done.

### 13. Reviewing Changes
As a core contributor you can review the changes done using:

	git checkout -b yourUser-master
	git pull https://github.com/yourUser/cdms.wiki.git master


### 14. Merging Changes (Only Contributors)
As a core contributors you can merge the changes done using:

    git checkout master
    git merge --no-ff yourUser-master
    git push origin master

After this, the wiki should be updated successfully. 

## About Link References

It's important that you take in mind that this wiki will be hosted on `MarczalTSIGP/cdms`, so when you develop a new page or update a document with a related link in the wiki, you should reference the right path to the project, even when it's not created yet, before the merge.


## To Tips and Hints

If you have interesting to improve you knowledge about this project, please access [Tips and Hints](https://github.com/lucasgeron/cdms/wiki/Tips-and-Hints).