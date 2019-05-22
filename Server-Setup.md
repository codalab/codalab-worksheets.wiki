It's very easy to run your own instance of CodaLab Worksheets!
You may want to do this if you'd like to tightly integrate CodaLab with your computational resources
or want to locally explore its features.

We package a helper script that orchestrates a full CodaLab server on your machine in our GitHub repo.
This script uses Docker to bring up all the necessary components.

# Requirements

All you need is a version of Docker and docker-compose compatible with docker-compose file version 3.5
Note that while Docker/docker-compose should work cross-platform, we only test deployment on Ubuntu.
If you'd like to deploy on Mac or Windows and run into issues, feel free to let us know, but those platforms
are not fully supported at the moment.

* [docker](https://docs.docker.com/install/) version 17.12.0+
* [docker-compose](https://docs.docker.com/compose/install/) version 1.18.0+

Make sure you have the source code:
    
    git clone https://github.com/codalab/codalab-worksheets

# Running

The basic command to start the CodaLab Service is 

    ./codalab_service.py start

**NOTE:** If you haven't set up an instance before, there are some initialization steps that need to be done, which you can add with the `-i` or `--initial-config` flag to the above command:

    ./codalab_service.py start -i

## Configuration

The `start` command takes a lot of options that let you configure your instance. Refer to `./codalab_service.py start --help` for a full list of arguments. The important ones are outlined below:

* `-w / --start-worker` [False]: Also start a Worker to run jobs on this machine 
* `--worker-dir` [`<repository root>/codalab-worker-scratch`]: Where to store temporary worker files. These need to stay on your filesystem due to Docker limitations.
* `-i / --initial-config` [False]: Run the one-time initialization script to create the root user and the home and dashboard worksheets
* `--codalab-user` [codalab]: Username for the Codalab admin account
* `--codalab-password` [codalab]: Password for the Codalab admin account
* `--http-port` [80]: Port for the HTTP server to listen on, you should change this if port 80 is busy on your machine
* `--rest-port` [None]: If specified, opens up the REST endpoint to the host on this port. Recommended value is 2900 if you're planning to run CLIs against this instance

Further tips about setting these values are outlined in the **Productionizing** section below.

## Choosing and Building Images

The script runs Codalab services by using particular Docker images that come with the Codalab packages installed on them. Normally we publish public image releases on [Dockerhub](https://hub.docker.com/u/codalab) for each version with the version as the tag of the image. Furthermore the latest released versions are always tagged with the `latest` tag.

When you bring up the Codalab service using this script, you can either choose one of these versions, or build the Docker images locally using your local version of the codebase and use those locally built images. By default, the script uses the `latest` version, pulling these images from Dockerhub before bringing up the service.

You can use a different version by using the `-v / --version` option. Please make sure docker images with the given version are found on Dockerhub.

### List of Docker Images and Containers for the Service

A full deployment of CodaLab Service consists of the following Docker containers running the associated images:

Docker Container | Image Used                   | Purpose
-----------------|------------------------------|-------------------------------------------------
 rest-server     | `codalab/server:<version>`   | REST API endpoint
 bundle-manager  | `codalab/server:<version>`   | bundle data and job scheduling
 frontend        | `codalab/frontend:<version>` | Web frontend
 mysql           | `mysql/mysql:5.53`           | Database
 nginx           | `nginx:1.12.0`               | Nginx server to route to REST API and frontend
 worker          | `codalab/worker:<version>`   | Worker that runs jobs

Furthermore two more docker images are used by the worker:

* `codalab/default-cpu:<version>`: Default job runtime environment for runs that don't use GPUs
* `codalab/default-gpu:<version>`: Default job runtime environment for runs that use GPUs

### Building Locally

You can build images using the `build` command like so:

    ./codalab_service.py build -v local

Build command by default builds the `server`, `frontend` and `worker` images. To build the default runtime environment images as well, pass the `all` argument like following:

    ./codalab_service.py build all -v local

WARNING: Building runtime environment images may take up to an hour due to the number of packages that need to be downloaded and installed.

You can then use this version when starting the service:

    ./codalab_service.py start -v local

As a convenience, the `start` command has a `-b / --build-locally` flag that builds the given version locally first:
    
    ./codalab_service.py start -b -v local

# Developing Locally

## Building

If you're actively developing and want to test your changes, use the `-d / --dev` flag to build/use a version of the front end docker image that mounts the repository and live propagates your edits.

If you're making back end changes, the same functionality is not yet supported and you need to rebuild the relevant Docker image after each change. To reduce build times, only rebuild the images that were changed by specifying the image like so:

    ./codalab_service.py build server -d -v local
    ./codalab_service.py build worker -d -v local

You can then start the service and the new images will be used:

    ./codalab_service.py start -d -v local

## Testing

You can use the `test` command to test the local instance like so:

    ./codalab_service.py test <tests>

Where `<tests>` can be any of the tests defined in the test suite or `all`. For a full list of tests, run
    
    ./codalab_service.py test --help

There's a convenience option for starting a service and immediately running tests on it:

    ./codalab_service.py start -w -t

(Note that you should probably start a worker if you're testing since tests need workers to run bundles)

Finally, the most likely usage in a local development scenario is:

    ./codalab_service.py start -b -d -w -t -v local

This command: 
* `-b`: Builds the images
* `-d`: In dev mode
* `-w`: Starts a worker
* `-t`: Runs tests
* `-v local`: Using the version tag `local` to avoid confusion

# Productionizing

If you want to  expose the instance to a larger set of users, there are a couple details to pay attention to:

## Persistent Storage

By default data files are stored in ephemeral Docker volumes. It's a good idea to store Codalab data on a persistent location on your host machine's disk if you're running real workflows on it. Here are a few configuration options you might want to set for a real-use persistent instance:

* `--codalab-home`: Path to store server configuration and bundle data files.
* `--mysql-mount`: Path to store DB configuration and data files.
* `--worker-dir`: Path to store worker configuration and temporary data files.
* `--bundle-store`: [EXPERIMENTAL] Another path to store bundle data. You can add as many of these as possible and bundle data will be distributed evenly across these paths. Good for when you mount multiple disks to distribute bundle data. WARNING: This is not fully supported and tested yet, but support is under development

## Security and Credentials

By default a lot of credentials are set to unsafe defaults. Here's a list of all credential options:

* `--codalab-username` [codalab]: Username of the admin account on the CodaLab platform
* `--codalab-password` [codalab]: Password of the admin account on the CodaLab platform
* `--mysql-root-password` [codalab]: Root password for the MYSQL database.
* `--mysql-user` [codalab]: MYSQL username for the CodaLab account on the MYSQL database
* `--mysql-password` [codalab]: MYSQL password for the CodaLab account on the MYSQL database

### SSL

By default the web interface is served over HTTP. If you have certificates for your domain, you can serve over HTTPS as well. To do so:

1. Ensure you have the certificate and key files in a path accessible to the service
2. Set the following options when starting the CodaLab service:

    * `--use-ssl`: If specified, use SSL
    * `--ssl-cert-file`: Path to the certificate file
    * `--ssl-key-file`: Path to the key file
3. And now, the web service will be served over Port 443 using SSL

## Ports to be exposed

Normally the service exposes a minimal number of port outside the Docker network. However, if for whatever reason you want direct access to the individual ports of the services, you can expose these at host ports of your choosing. If you're expecting real usage, you **need** to expose the REST port for CLI's to work. 2900 is the default port for the CLI and it's recommended to use port 2900 for the REST endpoint if possible.

* `--rest-port`: Port for REST API
* `--http-port` [80]: Port to serve HTTP from
* `--mysql-port`: Port to expose the MYSQL DB
* `--frontend-port`: Port to serve the React front-end component over

# Utilities and Multiple Instances

## Utilities

Service instances are by default named `codalab`. As a result if you list the running docker containers by running `docker ps`, you see a list like:

* `codalab_rest-server_1`
* `codalab_bundle-manager_1`
* `codalab_frontend_1`
* `codalab_mysql_1`
* `codalab_worker_1`
* `codalab_nginx_1`

You can use regular docker commands to interact with these images (such as `docker logs` or `docker inspect` or even `docker exec`), but it is recommended to use our script to do things like stopping, fully bringing down or restarting the entire instance at once. For these, the following utility commands are provided:

* `./codalab_service.py stop`: Stops (but doesn't clean up) any container for this instance
* `./codalab_service.py down`: Fully brings down (including cleaning up networks and volumes) this instance
* `./codalab_service.py restart`: Restarts this service
* `./codalab_service.py logs [-f/--follow] [-t/--tail N]`: Prints logs of all services
* `./codalab_service.py run [service] [cmd] [--no-root]`: Run the command `cmd` on the container that would normally be configured for the service `service` (one of `rest-server`, `bundle-manager`, `frontend`, `worker`, `mysql`, `nginx`) on a one-off docker container. Pass `--no-root` if you want to use the current user instead of root inside the container. Useful for one-off tasks and debugging issues.

## Multiple Instances

If for some reason you need to start more than one instance of the CodaLab service on the same machine, be careful about the following:

* Use the `--instance-name` option with all commands: The default name is `codalab` but you should give other instances distinct names and use that argument any time you want to interact with that instance
* Avoid disk mount clashing: If you're using host machine disk mounts to store data, make sure mountpoints are different for instances
* Avoid port clashing: If you're exposing ports, make sure you set different ports for different instances, at the very least you need to configure the `http-port` of later instances to something other than `80`.

# Advanced Configuration

For less common use cases, you might want to get your feet wet in Docker and docker-compose and provide a custom docker-compose file to override our configurations. You can use the `--user-compose-file` option to include a custom docker-compose file that will override any configuration you want. To understand our `compose` setup, please look into the source of `codalab_service.py` and the docker-related files in the `./docker/` directory.

## Configuration with Environment Variables

Some of the options can be set via environment variables instead of command line options. This is useful for sensitive options like passwords, and also useful for setting local defaults instead of reusing long argument lists.

Here's a list of options that can be configured via environment variables and the corresponding environment variable names:

* `version             : CODALAB_VERSION`
* `dev                 : CODALAB_DEV`
* `user_compose_file   : CODALAB_USER_COMPOSE_FILE`
* `start_worker        : CODALAB_START_WORKER`
* `initial_config      : CODALAB_INITIAL_CONFIG`
* `mysql_root_password : CODALAB_MYSQL_ROOT_PWD`
* `mysql_user          : CODALAB_MYSQL_USER`
* `mysql_password      : CODALAB_MYSQL_PWD`
* `codalab_user        : CODALAB_ROOT_USER`
* `codalab_password    : CODALAB_ROOT_PWD`
* `codalab_home        : CODALAB_SERVICE_HOME`
* `mysql_mount         : CODALAB_MYSQL_MOUNT`
* `worker_dir          : CODALAB_WORKER_DIR`
* `http_port           : CODALAB_HTTP_PORT`
* `rest_port           : CODALAB_REST_PORT`
* `frontend_port       : CODALAB_FRONTEND_PORT`
* `mysql_port          : CODALAB_MYSQL_PORT`
* `ssl_cert_file       : CODALAB_SSL_CERT_FILE`
* `ssl_key_file        : CODALAB_SSL_KEY_FILE`

This is it! 
Feel free to let us know if you run into any issues with deployment!
