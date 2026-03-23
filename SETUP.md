# Setup Guide

Step-by-step guide to set up the Laravel Docker environment from scratch.

---

## First Time Setup (New Project)

### 1. Go to the project directory

```bash
cd ~/Sites/laravel.me
```

### 2. Run the setup command

```bash
bin/setup
```

Or with a custom domain:

```bash
bin/setup shop.me
```

This will automatically:
- Build Docker images (PHP-FPM 8.3, Nginx 1.24)
- Start all containers (Nginx, PHP-FPM, MariaDB, Redis, MailCatcher)
- Download and install latest Laravel via Composer
- Copy Laravel files to `src/`
- Configure `.env` with Docker service settings
- Run database migrations
- Generate application key

### 3. Add the domain to your hosts file

The setup will prompt for your sudo password to do this automatically.
If it fails, run manually:

```bash
sudo sh -c 'echo "127.0.0.1 ::1 laravel.me" >> /etc/hosts'
```

### 4. Generate SSL certificate (optional)

```bash
bin/setup-ssl laravel.me
```

### 5. Access your application

| URL | Service |
|-----|---------|
| https://laravel.me | Laravel application |
| http://localhost:1080 | MailCatcher (email testing) |
| http://localhost:8080 | phpMyAdmin |

---

## Existing Project Setup

### 1. Clone or copy your project into `src/`

```bash
git clone git@github.com:yourrepo/project.git src
```

### 2. Start the containers

```bash
bin/start
```

### 3. Install dependencies

```bash
bin/composer install
```

### 4. Configure `.env` for Docker

```bash
bin/setup-install laravel.me
```

This sets:
- `DB_CONNECTION=mysql`, `DB_HOST=db`, `DB_DATABASE=laravel`, `DB_USERNAME=laravel`, `DB_PASSWORD=laraveldb`
- `REDIS_HOST=redis`, `CACHE_STORE=redis`, `SESSION_DRIVER=redis`, `QUEUE_CONNECTION=redis`
- `MAIL_HOST=mailcatcher`, `MAIL_PORT=1025`

### 5. Run migrations

```bash
bin/artisan migrate
```

### 6. Import existing database (if needed)

```bash
bin/mysql < your-database-dump.sql
```

### 7. Set up domain and SSL

```bash
sudo sh -c 'echo "127.0.0.1 ::1 laravel.me" >> /etc/hosts'
bin/setup-ssl laravel.me
```

---

## Daily Usage

### Start your day

```bash
cd ~/Sites/laravel.me
bin/start
```

### Stop when done

```bash
bin/stop
```

### Common commands

```bash
# Laravel Artisan
bin/artisan migrate
bin/artisan make:model Post -m
bin/artisan make:controller PostController
bin/artisan tinker
bin/artisan queue:work
bin/artisan schedule:run

# Composer
bin/composer install
bin/composer require laravel/sanctum
bin/composer update

# npm
bin/npm install
bin/npm run dev
bin/npm run build

# Database
bin/mysql                         # Open MySQL shell
bin/mysql < dump.sql              # Import database
bin/mysqldump > backup.sql        # Export database

# Logs
bin/log                           # Tail all logs
bin/log laravel.log               # Tail specific log

# Shell access
bin/bash                          # Enter container shell
bin/cli ls -la                    # Run single command
bin/root apt-get install nano     # Run as root

# Redis
bin/redis redis-cli ping
bin/redis redis-cli monitor

# Xdebug
bin/xdebug                        # Check status
bin/xdebug debug                   # Enable debugging
bin/xdebug off                     # Disable
bin/xdebug coverage                # Enable coverage

# File sync
bin/copyfromcontainer vendor       # Copy from container
bin/copytocontainer --all          # Copy to container
bin/fixowns                        # Fix ownership
bin/fixperms                       # Fix permissions
```

---

## Reset Everything

If something goes wrong and you need to start fresh:

```bash
# Stop and remove everything
bin/docker-compose --no-dev down -v

# Clean src directory
rm -rf src && mkdir src

# Run setup again
bin/setup
```

---

## Database Credentials

| Field    | Value     |
|----------|-----------|
| Host     | `db`      |
| Port     | `3306`    |
| Database | `laravel` |
| Username | `laravel` |
| Password | `laraveldb` |
| Root Password | `laraveldb` |

Use `db` as the host when connecting from inside Docker containers.
Use `127.0.0.1` or `localhost` when connecting from your host machine (e.g., TablePlus, DBeaver).

---

## Ports

| Port | Service | From Host |
|------|---------|-----------|
| 80   | Nginx HTTP | `http://localhost` or `http://laravel.me` |
| 443  | Nginx HTTPS | `https://localhost` or `https://laravel.me` |
| 1080 | MailCatcher UI | `http://localhost:1080` |
| 1025 | MailCatcher SMTP | Used internally by Laravel |
| 3306 | MariaDB | `mysql -h 127.0.0.1 -u laravel -plaraveldb laravel` |
| 6379 | Redis | `redis-cli -h 127.0.0.1` |
| 8080 | phpMyAdmin | `http://localhost:8080` |

---

## Troubleshooting

### "src directory is not empty" error

```bash
bin/docker-compose --no-dev down -v
rm -rf src && mkdir src
bin/setup
```

### Migration fails with "Connection refused"

The `.env` may still have `DB_CONNECTION=sqlite` or `DB_HOST=127.0.0.1`. Run:

```bash
bin/setup-install laravel.me
bin/artisan migrate
```

### Nginx not starting (SSL cert error)

This is fixed in the current Dockerfile — a self-signed cert is generated at build time. If it still fails:

```bash
bin/docker-compose --no-dev build app
bin/restart
```

### Permission denied errors

```bash
bin/fixowns
bin/fixperms
```

### Container won't start

```bash
# Check logs
docker logs laravelme-app-1
docker logs laravelme-phpfpm-1
docker logs laravelme-db-1

# Rebuild everything
bin/docker-compose --no-dev down -v
bin/docker-compose --no-dev build --no-cache
bin/setup
```

### Need to add a PHP extension

```bash
# Enter the container as root
bin/root bash

# Install the extension
docker-php-ext-install pdo_pgsql

# Or via pecl
pecl install mongodb
docker-php-ext-enable mongodb

# Exit and restart
exit
bin/restart
```

For permanent additions, add the extension to `images/php/8.3/Dockerfile` and rebuild:

```bash
bin/docker-compose --no-dev build phpfpm
bin/restart
```

---

## Linux-Specific Setup

If you're on Linux, for better file performance use the Linux-specific compose file:

```bash
# Before running bin/setup, copy the Linux compose file
cp compose.dev-linux.yaml compose.dev.yaml
```

Install required system packages:

```bash
sudo apt install curl libnss3-tools unzip
```

Add Xdebug firewall rule if needed:

```bash
sudo iptables -A INPUT -p tcp --dport 9003 -j ACCEPT
```
