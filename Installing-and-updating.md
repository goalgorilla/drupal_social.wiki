# Prerequisites 

We highly recommend using composer for installing and updating Open Social.

This is where you can get [Composer](https://getcomposer.org/download/), also for downloading it through drupal.org, you still need it for a proper installation.

# 1. Installation #

- [1.1 Quick Download & installation](#1.1)
- [1.2 Download & Installation for contributing](#1.2)
- [1.3 Download through Drupal.org](#1.3)

## <a name="1.1"></a> 1.1 Quick Download & installation ##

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

5. Add social.dev and mailcatcher.social.dev to your /etc/hosts file based on the ip of the docker machine.

    If necessary you can find the IP with this command on your host machine:
    ```
    docker-machine ls
    ```

6. Run the install script on your host machine. (The image name should be social_web, but if it's not working check it out with docker ps and change social_web in the line below accordingly)
    ```
    docker exec social_web bash /root/dev-scripts/install/install_script.sh
    ```

7. Add the proxy container.
    ```
    docker run -d -p 80:80 --name=proxy -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy
    ```

## <a name="1.3"></a> 1.3 Download & Installation through drupal.org ##

1. Download it through [Our project page](drupal.org/project/social)

2. Install it as normal

3. See any requirement errors? Be sure to run the following from your document root to install them correctly.

```
composer config repositories.drupal composer https://packages.drupal.org/8
composer require "drupal/address ~1.0"
```

# 2. Updating Open Social #

Currently there is no support for updating the site. If you want to have the latest code it is best to re-install the site.