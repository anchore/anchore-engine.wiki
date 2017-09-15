# Overview

The Anchore Engine is distributed as a [Docker Image](https://hub.docker.com/r/anchore/anchore-engine/) available from DockerHub. 

A PostgreSQL database is required to provide persistent storage for the Anchore Engine.

The Anchore Engine requires a single volume used to store configuration information and optionally certificates for TLS.

Anchore Engine can be run manually, using Docker Compose, Kubernetes or any container orchestration platform.

Note: In the example configuration /root/aevolume is used to hold the Anchore Engine data and configuration. Any directory can be chosen by the user. Ensure that if the default is changed from /root/aevolume that the corresponding entries in docker-compose.yaml or in the docker run command lines are updated.

## Configuration 

1. Create a directory to expose as a volume containing Anchore Engine configuration files

    mkdir -p /root/aevolume/config

2. Download the sample configuration file [config.yaml](https://github.com/anchore/anchore-engine/blob/master/scripts/docker-compose/config.yaml) from the scripts/docker-compose directory of the github project and save into the directory created in step #1

3. Edit the config.yaml file to specify your email and password for the admin user.
If you have a login for the [Anchore Navigator](https://anchore.io) uncomment the configuration options in the external_service_auths section and add your username and password to the auth parameter. This will configure the Anchore Engine to automatically synchronize policy bundles containing policies, whitelists and mappings from the Anchore Navigator.

```
credentials:
  default_user: 'admin'
  users:
    admin:
      password: 'foobar'
      email: 'admin@myemail.com'
      external_service_auths:
      #  anchoreio:
      #    anchorecli:
      #      auth: 'myanchoreiouser:myanchoreiopass'
      #auto_policy_sync: True
```

4. Create a directory to expose as a volume for PostgreSQL data

    mkdir -p /root/aevolume/db/


## Running Anchore Engine using Docker Compose  
To run Anchore Engine using Docker Compose the following additional steps must be performed:

1. Download the [docker-compose.yaml](https://github.com/anchore/anchore-engine/blob/master/scripts/docker-compose/docker-compose.yaml) file from the scripts/docker-compose directory of the github project.

2. [Optional] If running on Red Hat Enterprise Linux or CentOS with SELinux enabled:
The anchore-engine container needs to be run in in privileged mode to allow access to the Docker Socket.
Edit docker-compose.yaml to remove the comment (#) from the `privileged: true` configuration parameter.

3. Run 'docker-compose pull' to instruct Docker to download the required container images from DockerHub.

4. To start Anchore Engine run 'docker-compose up -d' 

5. To stop the Anchore Engine run `docker-compose down`

## Running Anchore Engine Manually

The Anchore Engine requires a PostgreSQL database. The database can be run as a container with a persistent volume or outside of your container environment.
The location of the PostgreSQL database is specified in the `config.yaml` file. 
The default configuration points to host `anchore-db` on port `5432`
Edit the `db-connect` connection string to specify the hostname and port on which you are running the PostgreSQL service.

`db_connect: 'postgresql+pg8000://postgres:mysecretpassword@anchore-db:5432/postgres'`

In the following example a PostgreSQL container is launched using the default volume created during the configuration step.

     docker run -d --name anchore-db  \
        -e POSTGRES_PASSWORD=mysecretpassword \
        -e PGDATA=/var/lib/postgresql/data/pgdata \ 
        -p 5432 \
        -v /root/aevolume/db/:/var/lib/postgresql/data/pgdata:Z \ 
        postgres:latest 


The Anchore Engine container can pulled from DockerHub
`docker pull docker.io/anchore/anchore-engine:latest`

This container should be expose two TCP ports: 8228 for the API Service and 8338 for the Kubernetes web hook.
The container should be run with two volumes: the configuration directory and the docker socket which is required by the container to access the host Docker daemon.

Note: If running on Red Hat Enterprise Linux or CentOS with SELinux enabled:
The anchore-engine container needs to be run in in privileged mode to allow access to the Docker Socket.
In this case add `--privileged` to the docker run command line.

     docker run -d --name anchore-engine \
        -p 8228:8228 \
        -p 8338:8338 \
        -v /root/aevolume:/config/:Z \ 
        -v /var/run/docker.sock:/var/run/docker.sock \
        anchore/anchore-engine:latest

## Running Anchore Engine on Docker for Mac

If you are running Anchore Engine using [Docker for Mac](https://www.docker.com/docker-mac) then it is recommended that a minimum of 4GB of RAM is allocated to Docker for Mac.
1. Click on the Moby (Whale) icon on the right side of the menu bar.
2. Select _Preferences_ 
3. Select _Advanced_
4. Increase _Memory_ to at least 4GB
5. Press _Apply & Restart_



## Next steps

Now that the Anchore Engine is installed and running head over to [Getting Started](https://github.com/anchore/anchore-engine/wiki/Getting-Started)

**Note:** When the Anchore Engine is launched for the first time it will synchronize feed data such as operating system vulnerabilities/CVEs from the Anchore service. The first sync may take 5 to 10 minutes based on the speed of your network connection. During this time any images added to the Anchore Engine will be queued up and analyzed immediately following the first sync.