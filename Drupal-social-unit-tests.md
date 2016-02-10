# Prerequisites
Read [this](https://docs.google.com/document/d/1ni79RnmcoEOaCSyG_c1gv7pmircZIov_gl-Q1E2OA7M/edit) document and follow the steps. In this document we’re going to assume all the steps in that document are followed and you’re able to work on this project with PHPStorm and all plugins that are mentioned in the several installation guides.

# Placement
To run the drupal core unit tests look at the `core/phpunit.xml.dist` file. There we can see that there are 3 different types of tests defined here. We have unit, kernel and functional tests.

To create the Drupal social unit tests need to be placed in certain predefined directories. You can find those directories in this file: `dev-scripts/phpunit.xml.dist`. This file is also be used to run the unit tests in the `dev-scripts/unit_tests.sh` script.

    docker exec -it social_web_1 bash /root/dev-scripts/unit-tests.sh

    
