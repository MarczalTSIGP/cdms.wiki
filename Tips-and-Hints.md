This guide will improve your knowledge and usage about cdms project.

## Check application integrity

To ensure the application is stable and every thing should be working we recomend you to run applications tests.

### 1. Start the Tests Container

**Note:** Make sure docker is running on your computer and your terminal is open at the cdms project folder.

	docker compose up tests -d 
    
### 2. Run Tests

To run **units tests** run:

    docker compose run --rm tests rails test

**Note: If the container is up and runing change `run --rm` to `exec`**

    
the output should be something like this: 


    Run options: --seed 32979

    # Running:

    .............................................................................................................................................................................................................................................................................................................

    Finished in 19.938551s, 15.0964 runs/s, 45.0384 assertions/s.
    301 runs, 898 assertions, 0 failures, 0 errors, 0 skips

----

To run **system tests**, start the **selenium** container running:

	docker compose up selenium -d 
    
than, run the command bellow to start views testing:

	docker compose exec tests rails test:system

**Note:** In system tests is recommended to use `exec` further than `run --rm`.    
A connection refused error will be trigger if you try to use `rum --rm`, due the many request attemps in a short period of time to the hosted's applications.
    
the output should be something like this:

	Run options: --seed 18240

    # Running:

    Capybara starting Puma...
    * Version 4.3.12 , codename: Mysterious Traveller
    * Min threads: 0, max threads: 4
    Capybara starting Puma...
    Capybara starting Puma...
    * Version 4.3.12 , codename: Mysterious Traveller
    * Version 4.3.12 , codename: Mysterious Traveller
    * Min threads: 0, max threads: 4
    * Min threads: 0, max threads: 4
    Capybara starting Puma...
    * Version 4.3.12 , codename: Mysterious Traveller
    * Listening on tcp://0.0.0.0:34747
    * Min threads: 0, max threads: 4
    * Listening on tcp://0.0.0.0:38253
    * Listening on tcp://0.0.0.0:43159
    * Listening on tcp://0.0.0.0:39693
    ........................................................................................................................

    Finished in 25.677456s, 4.6734 runs/s, 19.7839 assertions/s.
    120 runs, 508 assertions, 0 failures, 0 errors, 0 skips
    
Doing this, you ensure the application integrity before you start contribute to project.

## Check the code quality

To ensure the code quality of the application before you start developing run the commands bellow.    
**Note:** If the container is up and runing change `run --rm` to `exec`.

**Ruby code:**
    
    $ docker compose run --rm web bundle exec rubocop

**JS code:**
    
    $ docker compose run --rm web yarn run lint

**Brakeman:**

    $ docker compose run --rm web bundle exec brakeman --ignore-config config/brakeman.ignore

**Rubycritic:**

    $ docker compose run --rm web bundle exec rubycritic --format console
---

**TIPS TO RUN TESTS**


**Run Specify Test:** If you are developing some feature and needs to test's a specify method, you can run the command bellow setting the desire variables. 

	docker compose run --rm tests rails test test/controllers/users/dashboard_controller_test.rb:13
    
In this example, the tests container will only run the tests describled on `line 13` of `dashboard_controller_test.rb`.    

**Run Multiples Tests Files:** As well, you can perform a multiple file tests running the command bellow: 

	docker compose run --rm tests rails test test/controllers/users/

As expected, this will run all tests files inside the directed describled above.

## Watching System Tests

Trought VNC you can view what is running on the browser during system tests.   
To do this, you must use some vnc viewers application. We recommend the [RealVNC Viewer](https://www.realvnc.com/pt/connect/download/viewer/)

After download and install the VNC Viewer, start up the **selenium** container.

	docker compose up selenium -d 
    
Then, add a new conection to `localhost:5900` to your VNC Viewer.

Next, connect to the host you created using the password: `secret`.    
If it all works you should see a black screen with a white ubuntu logo as background as the image bellow

![VNC View conected hosted example](https://i.ibb.co/KzX05Lt/Screenshot-1.jpg).

**Note:** to a better perfomance, avoid to run many tests at same time.

To run system tests watching it perform on a browser you must run command as this:
    
    docker composer run --rm -e LAUNCH_BROWER=true tests bundle exec rails test path_to_some_test.rb

**Note:** The tests normally is extremely fast. Consider to keep VNC View window open, or add some sleep time in your test.


## Populate the application

To populate the application with some random data generated with [Faker](https://github.com/faker-ruby/faker).

	docker composer run --rm web rails db:populate 
    
**Note:** This command will erase all data from tables and populate with new entries. The output after the run should be something like this:

     ✔ Container cdms-db-1  Running                                                                                    0.0s
    Running seeds
    I, [2023-05-11T13:30:09.991574 #1]  INFO -- : Delete documentroles and populate with 8 registers
    I, [2023-05-11T13:30:17.191214 #1]  INFO -- : Delete users and populate with 30 registers
    I, [2023-05-11T13:30:17.685034 #1]  INFO -- : Delete audiencemembers and populate with 30 registers
    I, [2023-05-11T13:30:18.587194 #1]  INFO -- : Delete departments and populate with 30 registers
    I, [2023-05-11T13:30:19.123683 #1]  INFO -- : Delete departmentmodules and populate with 82 registers
    I, [2023-05-11T13:30:19.886405 #1]  INFO -- : Delete departmentusers and populate with 84 registers
    I, [2023-05-11T13:30:23.447819 #1]  INFO -- : Delete departmentmoduleusers and populate with 256 registers

**Important:** Make sure to use this command only in development enviroment.


## Simplify docker compose commands 


Develop with Docker can be stressfull because the long syntax command you must write to run a simple taks.    
To deal with this, we strongly recomend to set up aliases bash functions and  that can reduce the writing systax.

	

|  Original | Simplified |
| -------- | -------- | 
| **docker compose** container task_to_run| **dc** container task_to_run  | 
| **docker compose run --rm** container task_to_run | **dcr** container task_to_run |
| **dce compose exec** env_variables container **bundle exec** task_to_run | **dce** "env_variables container" "task_to_run"| 

**Note:** **dce** must recieve the values bettew  **"**   character. It should not work as expect if you run without it. 



To simplify your commands as the table describles, open your terminal and edit the **~/.bashrc** file. In this example, we will use **nano** as editor. 

	$ nano ~./bashrc

Paste the code bellow at the last lines to setup aliases and bash functions

    # CUSTOM ALIASES FOR DOCKER
    alias dc="docker compose"
    alias dcr="docker compose run --rm"
    dce() { docker compose exec "$1" bundle exec "$2" }

To finish, re-open your terminal and it will be working.    
Feel free to edit your own aliases and custom functions.



## Best pratices for Developing


| Type | MUST be used when a commit |
| -------- | -------- |
| feat | Adds a new feature to your application or library. |
| fix | Represents a bug fix for your application. |
| refactor | Represents a refactored code that neither fixes a bug nor adds a feature |
| docs | Represents a updates to documentation such as a the README or other markdown files
| test |  represents a including new or correcting previous tests |

**Note:** instructions based on the [The Angular Convention](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#type).

According to the table above, create a branch to develop your contributions using this pattern.

`issue_number` / `type` / `issue_description`   

**Example**: `49/feat/change-factories-to-use-faker`


###  Convetional Commits

The commit message should be structured as follows:

    <type> [optional scope]: <description>

    [optional body]

    [optional footer]

Read more about it at [conventionalcommits.org](https://www.conventionalcommits.org/pt-br/v1.0.0/).


## To contribute

If you have interesting to contribute for this project, please access [Contribute to the App](https://github.com/MarczalTSIGP/cdms/wiki/2.-Contribute-to-the-app).