# Acceptance test in Drupal Social with PHPStorm 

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