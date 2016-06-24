# Usage with Docker #

**If you want to see which containers are running:**
```
docker ps
```

**SSH into the container:**
```
docker exec -it social_web_1 bash
```
Here you can use _drush_ and _drupal list_.

**If you want to re-install, execute these commands in the social_web_1 container:**
```
drush sql-drop -y;
rm -f sites/default/settings.php
rm -f sites/default/settings.local.php
rm -rf sites/default/files
```

**Now run the install script on your host machine again.**
```
docker exec -it social_web_1 bash /root/dev-scripts/install/install_script.sh
```

**To view emails go to:**
```
mailcatcher.social.dev
```

**If you want to start the proxy:**
```
docker start proxy
```


# How to upgrade to the latest Docker version

1. Stop your docker machine: ``docker-machine stop``

2. Download and reinstall the docker toolbox. If needed it will ask to update Virtualbox, do this as well. https://www.docker.com/products/docker-toolbox

3. Start your docker machine: ``docker-machine start`` or using the quickstart terminal.

4. Start your containers and check if everything still works.

5. If there are problems upgrade the docker machine: ``docker-machine upgrade``
