<h1 align="center">docker-laravel</h1>

<div align="center">
  <p>Docker Configuration for Laravel</p>
  <img src="https://img.shields.io/badge/laravel-12.x%20|%2013.x-brightgreen.svg?logo=laravel&longCache=true" alt="Supported Laravel Versions" />
  <img src="https://img.shields.io/badge/php-8.3-blue.svg?logo=php&longCache=true" alt="PHP Version" />
  <img src="https://img.shields.io/badge/maintained%3F-yes-brightgreen.svg" alt="Maintained - Yes" />
  <img src="https://img.shields.io/badge/apple%20silicon%20support-yes-brightgreen" alt="Apple Silicon Support" />
  <a href="https://opensource.org/licenses/MIT" target="_blank"><img src="https://img.shields.io/badge/license-MIT-blue.svg" /></a>
</div>

## Table of contents

- [Docker Images](#docker-images)
- [Usage](#usage)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Custom CLI Commands](#custom-cli-commands)
- [Misc Info](#misc-info)
- [Known Issues](#known-issues)
- [License](#license)

## Docker Images

View Dockerfiles for the custom images:

- **PHP-FPM** — [`images/php/8.3/Dockerfile`](images/php/8.3/Dockerfile)
  - PHP 8.3 FPM with Composer, Node.js 20 LTS, Laravel Installer, and Xdebug
  - Extensions: pdo_mysql, mbstring, exif, pcntl, bcmath, gd, zip, intl, soap, opcache, sockets, redis, xdebug
- **Nginx** — [`images/nginx/Dockerfile`](images/nginx/Dockerfile)
  - Nginx 1.24 Alpine with mkcert for local SSL certificates

Third-party images used:

- [mariadb:10.6](https://hub.docker.com/_/mariadb) — Database
- [redis:7.2-alpine](https://hub.docker.com/_/redis) — Cache, sessions & queues
- [sj26/mailcatcher:v0.10.0](https://hub.docker.com/r/sj26/mailcatcher) — Email testing
- [linuxserver/phpmyadmin](https://hub.docker.com/r/linuxserver/phpmyadmin) — Database management (dev only)

## Usage

This configuration is intended to be used as a Docker-based development environment for Laravel.

Folders:

- `images`: Docker images for Nginx and PHP-FPM
- `env`: Environment variable configuration files
- `bin`: CLI helper scripts
- `src`: Laravel application source code (created during setup)

## Prerequisites

This setup assumes you are running Docker on a computer with at least 4GB of RAM allocated to Docker, a dual-core, and an SSD hard drive. [Download & Install Docker Desktop](https://www.docker.com/products/docker-desktop).

This configuration has been tested on Mac & Linux. Windows is supported through the use of Docker on WSL.

## Setup

### Automated Setup (New Project)

```bash
# Create your project directory then go into it:
mkdir -p ~/Sites/laravel.me
cd $_

# Download the docker-laravel files to your project directory, then run:
bin/setup
```

The default hostname is `laravel.me`. You can pass a custom domain as an argument:

```bash
bin/setup mydomain.test
```

The `bin/setup` command will:

1. Build and start all Docker containers (Nginx, PHP-FPM, MariaDB, Redis, MailCatcher)
2. Install the latest Laravel version using the Laravel Installer (`laravel new`)
3. Copy the Laravel files from the container into `src/`
4. Configure the `.env` file with Docker service settings (DB, Redis, MailCatcher)
5. Run `php artisan migrate`
6. Generate the application key
7. Add the domain to `/etc/hosts` (requires sudo password)
8. Generate an SSL certificate via mkcert
9. Fix file ownership and permissions

Note that since we need a write to `/etc/hosts` for DNS resolution, you will be prompted for your system password during setup.

After the setup completes, you should be able to access your site at `https://laravel.me`.

### Manual Setup

Same result as the automated setup above. Just replace `laravel.me` references with the hostname that you wish to use.

#### New Projects

```bash
# Create your project directory then go into it:
mkdir -p ~/Sites/laravel.me
cd $_

# Download the latest Laravel version with:
bin/download
# or specify a version:
# bin/download "v12.*"

# Copy files from the container to the host:
bin/copyfromcontainer --all

# Configure the Laravel .env for Docker:
bin/setup-install laravel.me

# Run database migrations:
bin/artisan migrate

# Set up the domain and generate SSL:
bin/setup-domain laravel.me

# Fix ownership and permissions:
bin/fixowns
bin/fixperms

open https://laravel.me
```

#### Existing Projects

```bash
# Create your project directory then go into it:
mkdir -p ~/Sites/laravel.me
cd $_

# Take a backup of your existing database:
bin/mysqldump > ~/Sites/existing/laravel.sql

# Replace with existing source code of your existing Laravel instance:
cp -R ~/Sites/existing src
# or: git clone git@github.com:myrepo.git src

# Start some containers, copy files to them and then restart the containers:
bin/start --no-dev
bin/copytocontainer --all  ## Initial copy will take a few minutes...

# If your vendor directory was empty, populate it with:
bin/composer install

# Import existing database:
bin/mysql < ../existing/laravel.sql

# Update database connection details in src/.env to use Docker credentials:
# DB_HOST=db
# DB_DATABASE=laravel
# DB_USERNAME=laravel
# DB_PASSWORD=laraveldb

# Or simply run setup-install to configure .env automatically:
bin/setup-install laravel.me

# Create a DNS host entry and setup Laravel base URL:
bin/setup-domain laravel.me

bin/restart

open https://laravel.me
```

### MariaDB vs MySQL

MariaDB 10.6 is set as the default database engine. Follow the instructions below if you want to use MySQL instead:

1. Comment out the `mariadb` db service in [`compose.yaml`](compose.yaml)
2. Uncomment the `mysql` db service block in [`compose.yaml`](compose.yaml)
3. Update the healthcheck password in [`compose.healthcheck.yaml`](compose.healthcheck.yaml) if you changed the root password

## Custom CLI Commands

- `bin/artisan`: Run the Laravel Artisan CLI. Ex. `bin/artisan migrate` or `bin/artisan make:model Post`
- `bin/bash`: Drop into the bash prompt of your Docker container. The `phpfpm` container should be mainly used to access the filesystem within Docker.
- `bin/cli`: Run any CLI command without going into the bash prompt. Ex. `bin/cli ls`
- `bin/clinotty`: Run any CLI command with no TTY. Ex. `bin/clinotty chmod u+x artisan`
- `bin/cliq`: The same as `bin/cli`, but pipes all output to `/dev/null`. Useful for a quiet CLI, or implementing long-running processes.
- `bin/composer`: Run the Composer binary. Ex. `bin/composer install`
- `bin/copyfromcontainer`: Copy folders or files from container to host. Ex. `bin/copyfromcontainer vendor`
- `bin/copytocontainer`: Copy folders or files from host to container. Ex. `bin/copytocontainer --all`
- `bin/docker-compose`: Support V1 (`docker-compose`) and V2 (`docker compose`) docker compose command, and use custom configuration files, such as `compose.yaml` and `compose.dev.yaml`.
- `bin/docker-stats`: Display container name, status for CPU, memory usage (in MiB and %), and memory limit of currently-running Docker containers.
- `bin/download`: Download a specific Laravel version to the container, with an optional version argument. Defaults to the latest version via `laravel new`. Ex. `bin/download` or `bin/download "v12.*"`
- `bin/fixowns`: This will fix filesystem ownerships within the container.
- `bin/fixperms`: This will fix filesystem permissions within the container.
- `bin/log`: Monitor the Laravel log files. Pass no params to tail all files. Ex. `bin/log laravel.log`
- `bin/mysql`: Run the MySQL CLI with database config from `env/db.env`. Ex. `bin/mysql -e "SHOW TABLES"` or `bin/mysql < laravel.sql`
- `bin/mysqldump`: Backup the Laravel database. Ex. `bin/mysqldump > laravel.sql`
- `bin/node`: Run the Node binary. Ex. `bin/node --version`
- `bin/npm`: Run the npm binary. Ex. `bin/npm install`
- `bin/redis`: Run a command from the redis container. Ex. `bin/redis redis-cli monitor`
- `bin/remove`: Remove all containers.
- `bin/removeall`: Remove all containers, networks, volumes, and images, calling `bin/stopall` before doing so.
- `bin/removenetwork`: Remove a network associated with the current directory's name.
- `bin/removevolumes`: Remove all volumes.
- `bin/restart`: Stop and then start all containers.
- `bin/root`: Run any CLI command as root without going into the bash prompt. Ex. `bin/root apt-get install nano`
- `bin/rootnotty`: Run any CLI command as root with no TTY. Ex. `bin/rootnotty chown -R www-data:www-data /var/www/html`
- `bin/setup`: Run the Laravel setup process to install Laravel from scratch, with optional domain name. Defaults to `laravel.me`. Ex. `bin/setup laravel.me`
- `bin/setup-domain`: Setup Laravel domain name. Ex. `bin/setup-domain laravel.me`
- `bin/setup-install`: Automates the configuration of the Laravel `.env` file with Docker service settings (DB, Redis, MailCatcher).
- `bin/setup-ssl`: Generate an SSL certificate for one or more domains. Ex. `bin/setup-ssl laravel.me api.laravel.me`
- `bin/setup-ssl-ca`: Generate a certificate authority and copy it to the host.
- `bin/start`: Start all containers, good practice to use this instead of `docker compose up -d`, as it may contain additional helpers.
- `bin/status`: Check the container status.
- `bin/stop`: Stop all project containers.
- `bin/stopall`: Stop all docker running containers.
- `bin/xdebug`: Set a custom xdebug.mode (Ex. `bin/xdebug debug`) or check the current status and get all available modes (Ex. `bin/xdebug`).

## Misc Info

### Install fails because project directory is not empty

The most common issue with a failed install is getting this error:

```
Error: The "src" directory is not empty.
```

This message occurs when something fails to execute correctly during an install, and a subsequent install is re-attempted. The `src` directory is no longer empty, which prevents creating a new project.

The workaround is to completely remove the assets from the previously attempted install:

```bash
bin/removeall
cd ..
rm -rf laravel.me
```

Then, create your new project directory again and re-attempt the install process. The `bin/removeall` command removes all previous Docker containers & volumes related to the specific project directory.

### Database

The hostname of each service is the name of the service within the `compose.yaml` file. So for example, MySQL's hostname is `db` (not `localhost`) when accessing it from within a Docker container. Redis's hostname is `redis`.

To connect to the MySQL CLI tool of the Docker instance, run:

```bash
bin/mysql
```

You can use the `bin/mysql` script to import a database, for example a file stored in your local host directory at `laravel.sql`:

```bash
bin/mysql < laravel.sql
```

You also can use `bin/mysqldump` to export the database. The file will appear in your local host directory at `laravel.sql`:

```bash
bin/mysqldump > laravel.sql
```

> Getting an "Access denied" error? Try running it as root with:
> ```bash
> bin/clinotty mysql -hdb -uroot -plaraveldb laravel < backup.sql
> ```

### Email / MailCatcher

View emails sent locally through MailCatcher by visiting [http://localhost:1080](http://localhost:1080). The mail configuration is automatically set up by `bin/setup-install`:

- **MAIL_HOST:** `mailcatcher`
- **MAIL_PORT:** `1025`

Note that port `1025` is the SMTP port (for sending), while port `1080` is the web interface (for reading).

### Redis

Redis is automatically configured as the default cache, session, and queue driver when running `bin/setup` on new installs.

The following is configured in the Laravel `.env` file:

```
CACHE_STORE=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
REDIS_HOST=redis
REDIS_PORT=6379
```

You may also monitor Redis by running:

```bash
bin/redis redis-cli monitor
```

### PhpMyAdmin

PhpMyAdmin is built into the `compose.dev.yaml` file. Simply open `http://localhost:8080` in a web browser.

These credentials can be used to log in to PhpMyAdmin:

- **Username:** `laravel`
- **Password:** `laraveldb`

### Xdebug & VS Code

Install and enable the PHP Debug extension from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-debug).

Create a `.vscode/launch.json` file in your project with the following contents:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Listen for Xdebug",
            "type": "php",
            "request": "launch",
            "port": 9003,
            "pathMappings": {
                "/var/www/html": "${workspaceFolder}/src"
            },
            "hostname": "localhost"
        }
    ]
}
```

Then enable Xdebug by running:

```bash
bin/xdebug debug
```

### Xdebug & PhpStorm

1. First, install the [Chrome Xdebug helper](https://chrome.google.com/webstore/detail/xdebug-helper/eadndfjplgieldjbigjakmdgkmoaaaoc). After installed, right click on the Chrome icon for it and go to Options. Under IDE Key, select PhpStorm from the list to set the IDE Key to "PHPSTORM", then click Save.

2. Next, enable Xdebug debugging in the PHP container by running: `bin/xdebug debug`.

3. Then, open `PhpStorm > Preferences > PHP` and configure:

    * `CLI Interpreter`
        * Create a new interpreter from the `From Docker, Vagrant, VM...` list.
        * Select the Docker Compose option.
        * For Server, select `Docker`. If you don't have Docker set up as a server, create one and name it `Docker`.
        * For Configuration files, add both the `compose.yaml` and `compose.dev.yaml` files from your project directory.
        * For Service, select `phpfpm`, then click OK.
        * Name this CLI Interpreter `phpfpm`, then click OK again.

4. Open `PhpStorm > Preferences > PHP > Debug` and ensure Debug Port is set to `9000,9003`.

5. Open `PhpStorm > Preferences > PHP > Servers` and create a new server:

    * For the Name, set this to the value of your domain name (ex. `laravel.me`).
    * For the Host, set this to the value of your domain name (ex. `laravel.me`).
    * Keep port set to `80`.
    * Check the "Use path mappings" box and map `src` to the absolute path of `/var/www/html`.

6. Go to `Run > Edit Configurations` and create a new `PHP Remote Debug` configuration.

    * Set the Name to the name of your domain (ex. `laravel.me`).
    * Check the `Filter debug connection by IDE key` checkbox, select the Server you just setup.
    * For IDE key, enter `PHPSTORM`.
    * Click OK to finish setting up the remote debugger in PhpStorm.

7. Open up `src/public/index.php` and set a breakpoint near the end of the file.

    * Start the debugger with `Run > Debug 'laravel.me'`, then open up a web browser.
    * Ensure the Chrome Xdebug helper is enabled by clicking on it and selecting Debug. The icon should turn bright green.
    * Navigate to your Laravel store URL, and Xdebug should now trigger the debugger within PhpStorm at the toggled breakpoint.

### Cloudflare Tunnel

These docker images have built-in support for Cloudflare Tunnel. It can be useful for testing implementations that require third-party integrations involving allow-listing domains.

To use it:

1. First, create a tunnel in Cloudflare Zero Trust and add the token to `env/cloudflare.env`.
2. Next, uncomment the Cloudflare Tunnel section in the main `compose.yaml`.
3. Finally, restart the containers with `bin/restart`.

In Cloudflare Tunnel configuration, configure the service URL to use type `HTTPS` and a URL of `{name of app container}:{HTTPS port of app container}`. For example, `laravelme-app-1:8443`. Enable the `No TLS Verify` option, since our local certificates are self-signed.

> **NOTE:** Do not leave instances with Cloudflare Tunnel enabled running long-term, as your instance is publicly available to the world. Turn off the tunnel container once testing is finished.

### Linux

Running Docker on Linux should be pretty straight-forward. Note that you need to run some [post install commands](https://docs.docker.com/install/linux/linux-postinstall/) as well as [installing Docker Compose](https://docs.docker.com/compose/install/) before continuing. These steps are taken care of automatically with Docker Desktop, but not on Linux.

Copy `compose.dev-linux.yaml` to `compose.dev.yaml` before installing Laravel to take advantage of this setup, which uses a full `src/` mount for better performance on Linux.

#### Install necessary dependencies

```bash
sudo apt install curl libnss3-tools unzip
```

#### The host.docker.internal hostname

The `host.docker.internal` hostname is used on Docker for Mac/Windows to reference the Docker daemon. On Linux, this hostname does not exist.

This hostname is [hard-coded in the php.ini file](images/php/8.3/conf/php.ini). To make this hostname resolve, add `"host.docker.internal:172.17.0.1"` to the `app.extra_hosts` parameter of `compose.yaml`, replacing `172.17.0.1` with the result of:

```bash
docker run --rm alpine ip route | awk 'NR==1 {print $3}'
```

You must also create a new entry in your `/etc/hosts` file using the same IP:

```
172.17.0.1 host.docker.internal
```

#### Extra settings

To enable Xdebug on Linux, you may also need to open port 9003 on the firewall by running:

```bash
sudo iptables -A INPUT -p tcp --dport 9003 -j ACCEPT
```

## Known Issues

There are currently no large known issues or workarounds needed to use docker-laravel with your Laravel project. If you find any, please report them!

## License

[MIT](https://opensource.org/licenses/MIT)
