# Tips and Hints




This guide will improve your knowledge and usage about cdms project.


## Check application integrity

To ensure the application is stable and every thing should be working we recomend you to run applications tests.

#### 1. Start the Tests Container

**Note:** Make sure docker is running on your computer and your terminal is open at the cdms project folder.

	docker compose up tests -d 
    
#### 2. Run Tests

To run **units tests** run:

    docker compose exec tests rails test
    
the output should be something like this: 


    Run options: --seed 32979

    # Running:

    .............................................................................................................................................................................................................................................................................................................

    Finished in 19.938551s, 15.0964 runs/s, 45.0384 assertions/s.
    301 runs, 898 assertions, 0 failures, 0 errors, 0 skips

----

to run **system tests**, start the **selenium** container running:

	docker compose up selenium -d 
    
than, run the command bellow to start views testing:

	docker compose exec tests rails test:system
    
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

#### 3. Tips to run Tests

**Run Specify Test:** If you are developing some feature and needs to test's a specify method, you can run the command bellow setting the desire variables. 

	docker compose run --rm tests rails test test/controllers/users/dashboard_controller_test.rb:13
    
In this example, the tests container will only run the tests describled on `line 13` of `dashboard_controller_test.rb`.    

**Run Multiples Tests Files:** As well, you can perform a multiple file tests running the command bellow: 

	docker compose run --rm tests rails test test/controllers/users/

As expected, this will run all tests files inside the directed describled above.

#### 4. Watching System Tests



Trought VNC you can view what is running on the browser during system tests.   
To do this, you must use some vnc viewers application. We recommend the [RealVNC Viewer](https://www.realvnc.com/pt/connect/download/viewer/)

After download and install the VNC Viewer, start up the **selenium** container.

	docker compose up selenium -d 
    
Then, add a new conection to `localhost:5900` to your VNC Viewer.

Next, connect to the host you created using the password: `secret`.    
If it all works you should see a black screen with a white ubuntu logo as background.

**Note:** to a better perfomance, avoid to run many tests at same time.

To run system tests watching it perform on a browser you must run command as this:
    
    docker composer run --rm -e LAUNCH_BROWER=true tests bundle exec rails test path_to_some_test.rb

**Note:** The tests normally is extremely fast. Consider to keep VNC View window open, or add some sleep time in your test.

## Populate the application with faker Data 

Simplify your docker compose commands 

Best Pratices with commom Commits




# To contribute

If you have interesting to contribute for this project, please access [Contribute to the App](https://github.com/MarczalTSIGP/cdms/wiki/2.-Contribute-to-the-app).