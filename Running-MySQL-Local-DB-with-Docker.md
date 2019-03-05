## Install and configure
Download and install Docker toolbox from [https://docs.docker.com/install/](https://docs.docker.com/install/)

([for Windows](https://docs.docker.com/toolbox/toolbox_install_windows/))
## Verify Docker is working
```
$ docker ps
CONTAINER ID        IMAGE                            COMMAND                CREATED             STATUS              PORTS                                      NAMES
```
## Download and run MySQL Docker image
```
$ docker run -p 3306:3306 --name musql1 -e MYSQL_ROOT_PASSWORD=password -d mysql:latest
```