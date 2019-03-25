## Install and configure
Download and install Docker toolbox from [https://docs.docker.com/install/](https://docs.docker.com/install/)
- ([for Windows](https://docs.docker.com/toolbox/toolbox_install_windows/)) for Win10 Pro & Ent it should be the Docker app
## Verify Docker is working
```
$ docker ps
CONTAINER ID        IMAGE                            COMMAND                CREATED             STATUS              PORTS                                      NAMES
```
## Download and run MySQL Docker image
- initial step
```
$ docker run -p 3306:3306 --name mysql1 -e MYSQL_ROOT_PASSWORD=password -d mysql:latest --default-authentication-plugin=mysql_native_password --sql-mode=""
```
- after intitial step, the container has been created, all you need to do to start/stop Image after a system reboot is run Docker and :
```
$ docker start/stop mysql1
```
## Verify that the container is running:
```
shell> docker ps
CONTAINER ID   IMAGE                COMMAND                  CREATED             STATUS                              PORTS                NAMES
a24888f0d6f4   mysql/mysql-server   "/entrypoint.sh my..."   14 seconds ago      Up 13 seconds (health: starting)    3306/tcp, 33060/tcp  mysql1
```
## Connecting to MySQL Server from within the Container
(password - password)
```
docker exec -it mysql1 mysql -uroot -p 
```
## Show DBs list and Create a new one
```
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.01 sec)

mysql> CREATE DATABASE questionator;
```

## Connection settings to the local MySQL instance
- Hostname: localhost 
(if you use docker-machine, get the hostname with ```docker-machine ip default```) 
- Port: 3306
- Database: questionator  
- Username: root  
- Password: password

Create **.env** file in **./server** directory with local config settings fot TYPEORM
```
TYPEORM_CONNECTION = mysql
TYPEORM_HOST = localhost
TYPEORM_USERNAME = root
TYPEORM_PASSWORD = password
TYPEORM_DATABASE = questionator
TYPEORM_PORT = 3306
TYPEORM_SYNCHRONIZE = false
TYPEORM_ENTITIES = src/entity/**/*.ts
TYPEORM_MIGRATIONS = src/migration/**/*.ts
TYPEORM_SUBSCRIBERS = src/subscriber/**/*.ts
TYPEORM_ENTITIES_DIR = src/entity
TYPEORM_MIGRATIONS_DIR = src/migration
TYPEORM_SUBSCRIBERS_DIR = src/subscriber
TYPEORM_MIGRATIONS_RUN = true
```
## Create the main schemas (run migrations)
```
cd server
npm run typeorm migration:run
```

## (Optional - TypeORM CLI commands)
- Add new migration
```
npm run typeorm migration:create -- -n MigrationName
```
- Create new Entity
```
npm run typeorm entity:create -- -n EntityName
```
see more at [https://typeorm.io/#/using-cli](https://typeorm.io/#/using-cli)