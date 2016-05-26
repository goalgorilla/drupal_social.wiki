# Acceptance test in Open Social with PHPStorm
See [How to run Behat tests Locally](https://github.com/goalgorilla/drupal_social/wiki/How-to-run-the-Behat-tests-locally)) for how to run the Behat tests.

## Installation and configuration

### Installation

1. Go to docker_build/drupal8/development

2. Update local composer: composer self-update

3. Update from composer file: composer update

4. Check if you have a vendor directory now

5. You are ready to roll

### Configuration
1. Open PHPStorm

2. Go to preferences

3. Go to "Languages & Frameworks" >> "PHP" >> "Behat"

4. Set the path to the behat directory to your newly created vendor directory (docker_build/drupal8/development/vendor/bin/behat)

5. Ready to roll