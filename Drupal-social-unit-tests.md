# Prerequisites
Read [this](https://docs.google.com/document/d/1ni79RnmcoEOaCSyG_c1gv7pmircZIov_gl-Q1E2OA7M/edit) document and follow the steps. In this document we’re going to assume all the steps in that document are followed and you’re able to work on this project with PHPStorm and all plugins that are mentioned in the several installation guides.

# Creating and running unit tests
To create the Drupal social unit tests need to be placed in certain predefined directories. These directories are added to the file: `public_html/profiles/social/phpunit.xml.dist`. 

## Running unit tests in Docker

To run the unit tests in a docker environment use the `dev-scripts/unit_tests.sh` script.

    docker exec -it social_web_1 bash /root/dev-scripts/unit-tests.sh

## Running tests in PHPStorm

To run the Drupal core unit tests add `unit-core` to the command argument --testsuite in the script. Try out that it works when calling `bash dev-scripts/run_docker_unit_tests.sh`

To run the unit tests on phpstorm first go to `public_html/drupal_build/drupal8/development/` and run.

     composer install

This will create binaries for the dev-tools in `public_html/drupal_build/drupal8/development/vendor/bin`

Now go the the phpstorm preferences and go to `Languages & Frameworks > PHP > PHPUnit` Here use the `Use custom autoloader` and point it to `public_html/drupal_build/drupal8/development/vendor/bin/phpunit`. For the default configuration you can set the `public_html/profiles/social/phpunit.xml.dist` file.

To run all the tests go to `run->edit-configurations` and add a PHPUnit task. In the task specify the testsuite option to drupal social:

     --testsuite social

It should also be possible to debug the code with Xdebug at the top right corner. It is also possible to run individual tests by using the right mouse button and select run / debug.



    
