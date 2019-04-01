It's very easy to run your own instance of CodaLab Worksheets!
You may want to do this if you'd like to tightly integrate CodaLab with your computational resources
or want to fully locally explore its features.

We package a helper script that orchestrates a full CodaLab server on your machine in our GitHub repo.
This script uses Docker to bring up all the necessary components.

## Requirements

All you need is a version of Docker and docker-compose compatible with docker-compose file version 3.5
Note that while Docker/docker-compose should work cross-platform, we only test deployment on Ubuntu.
If you'd like to deploy on Mac or Windows and run into issues, feel free to let us know, but those platforms
are not fully supported at the moment.

* [docker](https://docs.docker.com/install/) version 17.12.0+
* [docker-compose](https://docs.docker.com/compose/install/) version 1.18.0+

Make sure you have the source code:
    
    git clone https://github.com/codalab/codalab-worksheets

## Running

The basic command to run CodaLab is 

    ./docker/service/start-service.sh

**NOTE:** If you haven't set up an instance before, there are some initialization steps that need to be done, which you can add with the `-i` or `--init` flag to the above command:

    ./docker/service/start-service.sh -i

There are several ways to configure the service, mostly using environment variables.

These are listed below:

### Codalab version to run

The version being run is determined by the `CODALAB_VERSION` environment variable.
If the variable isn't set, `latest` is used, which should be the latest release of CodaLab.
You can set this variable to values like `0.3.0` to use older versions.

**Running locally modified versions:**

You can build the Docker images from the local codebase.
To do so, append the `-b` or `--build` flag to `start-service.sh`. This builds docker images using
your local code and tags the images with `$CODALAB_VERSION`. Make sure to set the `CODALAB_VERSION`
variable to something meaningful as your local images will be tagged with that.

    ./docker/service/start-service.sh -b

### Admin user configuration

The admin user credentials are determined by the following environment variables:

* `CODALAB_ROOT_USER [codalab]`
* `CODALAB_ROOT_PWD [testpassword]`

### Filesystem mount configuration

The service mounts certain files to your local filesystem for persistence. You can configure
where these are located. Note that since these files are written by the Docker container, they will
be owned by `root`, not your user account.

* `CODALAB_SERVICE_HOME [/var/lib/codalab/home/]`: Where backend config and state files are stored
* `CODALAB_BUNDLE_STORE [/var/lib/codalab/bundles/]`: Where the bundle data is stored (bulk of storage)
* `CODALAB_MYSQL_MOUNT [/var/lib/codalab/mysql/]`: Where the database files are stored

### Database configuration

The following can be configured for the database, as you might want more secure
passwords for serious deployments [default values in square brackets]:
* `CODALAB_MYSQL_ROOT_PWD [mysql_root_pwd]`: Password of the `root` user for the database
* `CODALAB_MYSQL_USER [bundles_user]`: Username of the Codalab user for the database
* `CODALAB_MYSQL_PWD [mysql_pwd]`: Password of the Codalab user for the database

### Port configuration

Codalab uses some ports internally but these are exposed to your host machine in case you need them.
You shouldn't need to modify these unless these ports are not free, in which case you can use any port
you'd like for them.

* `CODALAB_HTTP_PORT [80]`: Port where the nginx server listens (and routes rest requests to rest server and frontend to the react server)
* `CODALAB_REST_PORT [2900]`: Port where the rest server listens (and where the CLI should talk to)
* `CODALAB_FRONTEND_PORT [2700]`: Port where react frontend is served
* `CODALAB_MYSQL_PORT [3306]`: Port where the MySQL DB binds to on `localhost`

### Worker configuration

By default only the backend infrastructure of Codalab is brought up, but you can also start one
Codalab worker to run jobs locally on your machine.

To start a worker, append the `-w` or `--worker` flag to `start-service.sh`:
    
    ./docker/service/start-service.sh -w

There are a few worker related environment variables that can be configured:

* `CODALAB_WORKER_DIR [/var/lib/codalab/worker-dir/]`: Where the worker state files and local files are stored
* `CODALAB_WORKER_NETWORK_NAME [codalab-worker-network]`: Name for the Docker network that includes the worker Docker container and the Docker containers of all the runs running at the time.

## Configuration cheat sheet

The `start-service.sh` script has the following options:

Here's a comprehensive list of environment variables you can set, their explanation,
and default values:

* `CODALAB_MYSQL_ROOT_PWD`: Root password for the database (`mysql_root_pwd`) 
* `CODALAB_MYSQL_USER`: MYSQL username for the Codalab MYSQL client (`bundles_user`) 
* `CODALAB_MYSQL_PWD`: MYSQL password for the Codalab MYSQL client (`mysql_pwd`) 
* `CODALAB_ROOT_USER`: Codalab username for the Codalab admin user (`codalab`) 
* `CODALAB_ROOT_PWD`: Codalab password for the Codalab admin user (`testpassword`) 
* `CODALAB_SERVICE_HOME`: Path on the host machine to store home directory of the Codalab server (`/var/lib/codalab/home/`) 
* `CODALAB_BUNDLE_STORE`: Path on the host machine to store Codalab bundle contents (`/var/lib/codalab/bundles/`) 
* `CODALAB_MYSQL_MOUNT`: Path on the host machine to store MYSQL data files of the Codalab database (`/var/lib/codalab/mysql/`) 
* `CODALAB_WORKER_DIR`: Path on the host machine to store Codalab worker working files, used if worker is specified (`/var/lib/codalab/worker-dir/`) 
* `CODALAB_WORKER_NETWORK_NAME`: Name for the docker network that includes the worker and all the container docker networks (codalab_worker_network)
* `CODALAB_HTTP_PORT`: Port for the nginx server to listen on and route to the other components (`80`) 
* `CODALAB_REST_PORT`: Port for the REST server to listen on (`2900`) 
* `CODALAB_FRONTEND_PORT`: Port for the frontend server to listen on (`2700`) 
* `CODALAB_MYSQL_PORT`: Port for the MYSQL database to bind on the host (`3306`) 
* `CODALAB_VERSION`: Version of Codalab to bring up and tag to use if --build option given (`latest`) 
  

Here's a list of arguments you can pass to control which services are brought up:

* `-b --build`: Build docker images first 
* `-w --worker`: Start a CodaLab worker as well 
* `-t --test`: Run tests as well, fail if tests fail 
* `-h --help`: get usage help 
* `-s --stop`: Just stop the service 

## Test it out

For example build with your local changes, for first time use, and add a worker:

    ./docker/service/start-service.sh -i -b -w

Navigate to [http://localhost](http://localhost).

Try signing up for an account, creating some worksheets and bundles.

Try out the CLI:

    cl run date -t

## Stopping everything

You can individually stop the docker containers, but the `-s` or `--stop` flag stops all the containers for you:

    ./docker/service/start-service.sh -s

## Running tests

The `-t` or `--test` flag also runs a test suite against the Codalab instance. Note that this requires the `MySQL-python` package to be installed locally, and it also installs the codalab CLI locally on your machine with several of its dependencies. Make sure to start a worker as well with the `-w` flag so the test runs may go through:

    ./docker/service/start-service.sh -w -t


That's it!
