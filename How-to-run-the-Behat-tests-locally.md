We supply a Behat and Selenium container with VNC server which should be used to run the tests. To debug and create tests we recommend this VNC viewer client:
https://www.realvnc.com/download/viewer/

1. Check that the Selenium and Behat containers are running

    `docker ps`

2. If the containers are not running execute these commands in the root of your project (sometimes the Selenium container is a bit buggy):

    `docker stop social_selenium`

    `docker rm social_selenium`

    `docker-compose up -d`

3. Check the VNC port of the selenium 5900 container with `docker ps`

4. Add the ip of the docker machine `docker-machine ls` with the VNC port in the VNC client.

5. Password = secret

6. Go inside the Behat container `docker exec -it social_behat bash`

7. Go to `cd /var/www/html/profiles/contrib/social/tests/behat`

8. Run a Behat tests: 
    `/var/www/vendor/bin/behat --tags "DS-233"`
