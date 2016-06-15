 **Warning** This can break up your docker-machine make backups of everything you want to keep before trying this, at your own risk.

Using NFS will speed up local development for OSX significantly, see [issue 117](https://github.com/goalgorilla/drupal_social/issues/117). 
The easiest method for now is to utilize the [docker-machine-nfs tool](https://github.com/adlogix/docker-machine-nfs).


1. Download and install the tool.

    `curl -s https://raw.githubusercontent.com/adlogix/docker-machine-nfs/master/docker-machine-nfs.sh |
     sudo tee /usr/local/bin/docker-machine-nfs > /dev/null &&
     sudo chmod +x /usr/local/bin/docker-machine-nfs`

2. Setup an existing docker machine to use NFS. Use the name of your docker machine `docker-machine ls`.

    `docker-machine-nfs default`

3. In case of errors check the exports file /etc/exports, for example if you have used vagrant in the past. A way to switch from vagrant projects to docker would be to run the command again to fix it `docker-machine-nfs default`