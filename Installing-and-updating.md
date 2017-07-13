# Prerequisites 

We highly recommend using composer for installing and updating Open Social.

This is where you can get [Composer](https://getcomposer.org/download/), also for downloading it through drupal.org, you still need it for a proper installation.

## Server requirements
Pictures that are made on a mobile phone often do not have the correct orientation. To automatically set the correct orientation to images uploaded from your mobile phone you should have the `php exif` extension installed. This requirement is not mandatory and everything (except for autorotation) will work properly. See the PHP documentation [here](http://php.net/manual/en/book.exif.php) for more details.

# 1. Installation #

- [1.1 Quick Download & installation (RECOMMENDED)](#1.1)
- [1.2 Download & Installation for contributing](#1.2)
- [1.3 Download through Drupal.org](#1.3)
- [1.3.1 Installation of Social User Export] (#1.3.1)
- [1.3.2 Installation of Social Login] (#1.3.2)
- [1.4 Installing on Pantheon](#1.4)

## <a name="1.1"></a> 1.1 Quick Download & installation (RECOMMENDED) ##

1. Run this command and replace DIRECTORY with the directory of your choice this is where Open Social will be installed.

    ```
    composer create-project goalgorilla/social_template:dev-master DIRECTORY --no-interaction
    ```

2. The Drupal Root is in DIRECTORY/html. 

3. You can install drupal through the browser as any other drupal installation or use drush site-install to install the profile:

    ```
    drush -y site-install social --db-url=mysql://root:root@db:3306/social
    ```

4. That's it, the site is installed!


## <a name="1.2"></a> 1.2 Download & Installation for contributing ##

We supply docker-compose files and Docker containers to quickly get you started on your local environment.

### 1.2.1 Install Docker Toolbox ###
Download and install the [toolbox](https://www.docker.com/docker-toolbox).

Note that the docker projects have to be somewhere in your /Users/ directory in order to work (limitation for Mac and Windows). Note that /Users/< name >/Sites/Docker is fine.

### 1.2.2 Install Open Social Containers and site ###

1. Start a docker machine (docker quickstart icon).

2. Clone this repository to the directory of your choice (e.g. ~/Sites/social).

3. Go inside the folder in which you cloned this repository (where the composer.json and docker-compose.yml file is).

4. Run composer installation which will create a html directory with the distribution and drupal core in it.
 
    ```
    composer install
    ```

5. Build and start the docker containers.

    ```
    docker-compose up -d
    ```

    This will build multiple containers (see the Dockerfile in docker_build/drupal8) and all the dependencies.

6. Add social.dev and mailcatcher.social.dev to your /etc/hosts file based on the ip of the docker machine.

    If necessary you can find the IP with this command on your host machine:
    ```
    docker-machine ls
    ```

7. Run the install script on your host machine. (The image name should be social_web, but if it's not working check it out with docker ps and change social_web in the line below accordingly)

    ```
    docker exec social_web bash /var/www/scripts/social/install/install_script.sh
    ```

8. Add the proxy container.

    ```
    docker run -d -p 80:80 --name=proxy -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy
    ```

## <a name="1.3"></a> 1.3 Download & Installation through drupal.org (not recommended) ##

1. Download it through [Our project page](http://www.drupal.org/project/social)

2. Install it as normal

3. See any requirement errors? Be sure to run the following from your document root to install them correctly.

    ```
    composer config repositories.drupal composer https://packages.drupal.org/8
    composer require "drupal/address ~1.0"
    composer require "drupal/social_auth 1.0-beta3"
    composer require "facebook/graph-sdk ^5.4"
    composer require "google/apiclient ^2.1"
    composer require "php-http/curl-client ^1.6"
    composer require "guzzlehttp/psr7 ^1.3"
    composer require "php-http/message ^1.4"
    composer require "happyr/linkedin-api-client ^1.0"
    composer require "abraham/twitteroauth ^0.7.2"
    composer require "swiftmailer/swiftmailer 5.4.8"
    ```

## <a name="1.3.1"></a> 1.3.1 Installation of Social User Export ##

Did you download Open Social through drupal.org and not composer? And you want to use the Social User CSV export? Follow these additional installation steps when you see the message: "CSV Serialization requires the League\Csv library." 

1. We need to add the library for csv_serialization:

```
composer require drupal/csv_serialization
```

## <a name="1.3.2"></a> 1.3.2 Installation of Social Login ##

Did you download Open Social through drupal.org and not composer? And you want to use the Social Login? 
Follow these additional installation steps.

We need to add the library for being able to use our social login feature:

```
composer require facebook/graph-sdk:^5.4
composer require google/apiclient:^2.1
composer require php-http/curl-client:^1.6
composer require guzzlehttp/psr7:^1.3
composer require php-http/message:^1.4
composer require happyr/linkedin-api-client:^1.0
composer require abraham/twitteroauth:^0.7.2
```

# 2. Updating Open Social #

There will be a supported update path for Open Social since release beta1. It is best to update Open Social first on a local development environment to test potential issues. Before you push to production you should make sure everything is enabled properly and your configuration changes are still implemented.

Note that the update process is very similar to [Drupal Core](https://www.drupal.org/docs/7/updating-your-drupal-site/update-procedure-in-drupal-8) with the exception that the provided configuration changes will need to be re-imported via Features.

**1. Get the latest code.**

If you are using Composer you should be able to update to the latest version with this command:

`
composer update
`

If you have downloaded the files from Drupal.org initially updating will take more time because you will need to remove all the old files and folders manually and replace with the newly downloaded files. Make sure to re-add any extra themes, modules, settings.php etc. as well. Next to that you have to download the dependencies again by using, this is because the vendor folder got removed. 

```
composer config repositories.drupal composer https://packages.drupal.org/8
composer require "drupal/address ~1.0"
```

**2. Clear caches.**

With Drush:

`
drush cache-rebuild
`

Or at: /admin/config/development/performance.

**3. Run database updates.**

With Drush:

`
drush updb
`

`
drush entup
`

Or run /update.php on your site.

**4. Revert Features of bundle Social.**

Be careful when reverting features since this will overwrite any changes you made to the configuration in the Open Social Features.

With Drush:

`
drush -y fra --bundle=social
`

Or enable features_ui module and go to /admin/config/development/features. Make sure to select the bundle 'Social' in the form. Now go to the 'Differences' tab and select which changes you would like to import.

Note: at the moment not all changes are imported correctly, e.g. block configuration when using a subtheme instead of the Social Base theme. If this is the case it is best to review all the changes and change configuration manually if needed.

**5. Finalising installation.**

That's it! Open Social is updated to the latest version on your local environment. Depending on your own workflow you may want to re-do this on another environment or export the configuration and add the changes to version control.

## <a name="1.4"></a> 1.4 Installation on Pantheon ##

See this amazing contribution by the Drupal Community at https://github.com/lquessenberry/OpenSocialOnPantheon
to get Open Social installed on Pantheon.