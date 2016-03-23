# 1. Installation #

## 1.1 Installation with Drush ##

1. Clone this repository to the directory of your choice (e.g. ~/Sites/social).

2. The Drupal Root is in the public_html directory.

3. Use drush site-install to install the profile:

    ```
    drush -y site-install social --db-url=mysql://root:root@db:3306/social
    ```

4. That's it, the site is installed. Now you just have to configure your Apache.

## 1.2 Installation with Docker ##

We supply docker-compose files and Docker containers to quickly get you started on your local environment.

### 1.2.1 Install Docker Toolbox ###
Download and install the [toolbox](https://www.docker.com/docker-toolbox).

Note that the docker projects have to be somewhere in your /Users/ directory in order to work (limitation for Mac and Windows). Note that /Users/<name>/Sites/Docker is fine.

### 1.2.2 Install Drupal Social Containers and site ###

1. Start a docker machine (docker quickstart icon).

2. Clone this repository to the directory of your choice (e.g. ~/Sites/social).

3. Go inside the folder in which you cloned this repository (where the docker-compose.yml file is).

4. Build and start the docker containers.
    ```
    docker-compose up -d
    ```

    This will build multiple containers (see the Dockerfile in docker_build/drupal8) and all the dependencies.

5. Add social.dev and mailcatcher.social.dev to your /etc/hosts file based on the ip of the docker machine.

    If necessary you can find the IP with this command on your host machine:
    ```
    docker-machine ls
    ```

6. Run the install script on your host machine.
    ```
    sh docker_build/drupal8/install_script.sh
    ```

7. Add the proxy container.
    ```
    docker run -d -p 80:80 --name=proxy -v /var/run/docker.sock:/tmp/docker.sock:ro jwilder/nginx-proxy
    ```

## 1.3 Installation with Drupal Interface ##

1. Put the contents of the public_html directory in a website root.

2. Go to install.php in the browser.

3. Do a normal installation and select install profile: Social.

4. Continue to follow the steps. You should be able to use the site as expected.

# 2. Updating Drupal Social #

Currently there is no support for updating the site. If you want to have the latest code it is best to re-install the site.