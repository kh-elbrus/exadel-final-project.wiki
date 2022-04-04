## Wagtail

![Banner](https://yasoob.me/images/fci_docker/header.png)

### What is it

Wagtail is an open-source content management system built on Django, with a strong community and commercial support. It's focused on user experience and offers precise control for designers and developers.

### Features

- A fast, attractive interface for authors
- Complete control over front-end design and structure
- Scales to millions of pages and thousands of editors
- Fast out of the box, cache-friendly when you need it
- Content API for 'headless' sites with de-coupled front-end
- Runs on a Raspberry Pi or a multi-datacenter cloud platform
- StreamField encourages flexible content without compromising the structure
- Powerful, integrated search, using Elasticsearch or PostgreSQL
- Excellent support for images and embedded content
- Multi-site and multi-language ready
- Embraces and extends Django

### Programming language & Framework 

- Python & Django based

### Project structure

App structure:

```
├───app
│   ├───app
│   │   ├───settings
│   │   ├───static
│   │   │   ├───css
│   │   │   └───js
│   │   └───templates
│   ├───home
│   │   ├───migrations
│   │   ├───static
│   │   │   └───css
│   │   └───templates
│   │       └───home
│   └───search
│       └───templates
│           └───search
├───db_backup
├───nginx
│   ├───config
│   └───ssl
├───scripts
│   └───db
└───src
```

### Containerize application 

For configuring, set upping application & deploying into a docker container, following decision was made:

- using `PostgreSQL` as the main database
- using `Nginx` as a proxy with forward to web app
- using `gunicorn` as a wsgi server
- using `SSL` connection(self-signed)
- using `cron job` for scheduling backup of a database

#### Postgresql 

To start using PostgreSQL it is necessary to create a service in the `docker-compose.yml` file:

```
...
    postgres:
        container_name: postgres
        restart: always
        image: postgres:latest
        volumes:
            - ./db_backup:/db_backup
        env_file:
            - .env
        environment:
            - POSTGRES_DB=${POSTGRES_DB}
            - POSTGRES_USER=${POSTGRES_USER}
            - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
        ports:
            - "5432:5432"

```

There're a few interesting moments:
- `image` - using the official docker image
- `volumes` - created folder db_backup will store backups files
- `env_file` - file that stores sensitive data 
- `environment` - transfer environment variables to container

#### Wagtail

In order to configure and run the application, there are several steps to follow. 

Step 1. Changing Dockerfile

The most important parts are:
- creating user - `wagtail` that will have access to the `/vol/*`, `/app`
- copping app files into docker container `/app`
- creating new folders inside docker container `/vol/web/static` & `/vol/web/media` it's necessary to store all static & media files that will be shared with Nginx. 

```Dockerfile
FROM python:3.8.1-slim-buster
RUN useradd wagtail
EXPOSE 8000
ENV PYTHONUNBUFFERED=1 \
    PORT=8000
RUN apt-get update --yes --quiet && apt-get install --yes --quiet --no-install-recommends \
    build-essential \
    libpq-dev \
    libmariadbclient-dev \
    libjpeg62-turbo-dev \
    zlib1g-dev \
    libwebp-dev \
 && rm -rf /var/lib/apt/lists/*
COPY requirements.txt /
RUN pip install -r ./requirements.txt
WORKDIR /app
RUN chown wagtail:wagtail /app
COPY --chown=wagtail:wagtail . .
RUN mkdir -p /vol/web/media
RUN mkdir -p /vol/web/static
RUN chown -R wagtail:wagtail /vol/
RUN chmod -R 755 /vol/web
USER wagtail
```

---

Step 2. Updating main settings files

The files of the application are stored in:

- `./app/app/settings/base.py` 
- `./app/app/settings/dev.py`
- `./app/app/settings/prod.py`

In the file `base.py` should setup the database connection:

```py
...
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "HOST": os.environ.get("POSTGRES_HOST"),
        "NAME": os.environ.get("POSTGRES_DB"),
        "USER": os.environ.get("POSTGRES_USER"),
        "PASSWORD": os.environ.get("POSTGRES_PASSWORD"),
    }
}
```
In this example using `os.environ.get` means that the application will use the environment variables previously passed in the docker-compose file.

After set upping database needed configure static & media files:

```py
...
STATICFILES_FINDERS = [
    'django.contrib.staticfiles.finders.FileSystemFinder',
    'django.contrib.staticfiles.finders.AppDirectoriesFinder',
    'compressor.finders.CompressorFinder',
]

STATICFILES_DIRS = [
    os.path.join(PROJECT_DIR, 'static'),
]

STATIC_ROOT = '/vol/web/static/'
STATIC_URL = '/static/'

MEDIA_ROOT = '/vol/web/media/'
MEDIA_URL = '/media/'
```

In the `STATIC_ROOT` & `MEDIA_ROOT` constants stored full path to the folder that was created with Dockerfile

In the file, `dev.py` should grep SECRET_KEY and put it into the .env file

```py
...
# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = os.environ.get("DJ_SECRET_KEY")
```

#### Nginx

Step 1. Generate SSL certs(self-sign)

`openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ./nginx/ssl/wagtail.key -out ./nginx/ssl/wagtail.crt`

Step 2. Create new Nginx configs

The file `./nginx/config/nginx.conf` contains:

```conf
user  nginx;
worker_processes  1;
error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;
events {
    worker_connections  1024;
}
http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
    access_log  /var/log/nginx/access.log  main;
    sendfile        on;
    #tcp_nopush     on;
    keepalive_timeout  65;
    #gzip  on;
    include /etc/nginx/conf.d/wagtail.conf;
}
```

An important part is the last line where it's including another new configuration file

The `./nginx/wagtail.conf`:

```conf 
server {
    listen 80;
    server_name nginx;
    charset utf-8;

    return 301 https://$server_name$request_uri;

}

server {
    listen 443 ssl;
    server_name wagtail;

    ssl_certificate_key /etc/nginx/ssl/wagtail.key;
    ssl_certificate /etc/nginx/ssl/wagtail.crt;

    ssl_prefer_server_ciphers On;
    ssl_protocols SSLv3 TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers ECDH+AESGCM:DH+AESGCM:ECDH+AES256:DH+AES256:ECDH+AES128:DH+AES:ECDH+3DES:DH+3DES:RSA+AES:RSA+3DES:!aNULL:!MD5:!DSS;

    client_max_body_size 10M;

    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    location /static/ {
        alias /static/;
        access_log on;
        gzip             on;
        gzip_min_length  1000;
        gzip_types      application/x-javascript text/css;
        if ($request_filename ~* \.(ico|css|js|gif|jpe?g|png)$) {
               expires 72h;
        }
    }
    location / {
        proxy_pass http://web:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

This configuration means that any connection via HTTP will automatically be redirected to HTTPS.
Also specified certs that Nginx should use, the path to static files, and proxy URL to our wagtail application.

Step 3. Create a Dockerfile

The file `./nginx/Dockerfile` contains:

```Dockerfile
FROM nginx

RUN mkdir /etc/nginx/ssl
RUN chmod 700 /etc/nginx/ssl
COPY ./ssl/wagtail.crt /etc/nginx/ssl/wagtail.crt
COPY ./ssl/wagtail.key /etc/nginx/ssl/wagtail.key

RUN rm /etc/nginx/nginx.conf
ADD ./config/nginx.conf /etc/nginx/nginx.conf

ADD ./config/wagtail.conf /etc/nginx/conf.d/wagtail.conf
```

In this file, most important commands are - creation directories for SSL certs & copping Nginx configs

#### Docker-Compose 

Wagtail:

```yml
services:
    web:
        restart: always
        build: ./app
        expose:
            - "8000"
        volumes:
            - ./app:/app
            - static_volume:/vol/web/static
        env_file:
            - .env
        environment:
            - POSTGRES_HOST=${POSTGRES_HOST}
            - POSTGRES_DB=${POSTGRES_DB}
            - POSTGRES_USER=${POSTGRES_USER}
            - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
        links:
            - postgres:postgres
        depends_on:
            - postgres
        command: >
            sh -c "python manage.py migrate &&
                   python manage.py collectstatic &&
                   gunicorn app.wsgi:application --reload -w 2 -b :8000"
...
```

Build wagtail image will be via `./app/Dockerfile`, set upping volumes for rapid configuring application and getting access to static files, transfer to container Postgres environment variables, and running migrations, collectstatic - it's will copping all static files to `/vol/web/static/` directory. Also using `gunicorn` as wsgi with 2 workers on 8000 port.

Nginx:

```yml
...
    nginx:
        restart: always
        build: ./nginx
        ports:
            - "80:80"
            - "443:443"
        volumes:
            - static_volume:/static
        volumes_from:
            - web
        links:
            - web:web
        depends_on:
            - web
...
```

Build wagtail image will be via `./nginx/Dockerfile`, sharing static files to Nginx container via `static_volume`.

Postgres:

```yml
...
 postgres:
        restart: always
        image: postgres:latest
        volumes:
            - ./db_backup:/db_backup
        env_file:
            - .env
        environment:
            - POSTGRES_DB=${POSTGRES_DB}
            - POSTGRES_USER=${POSTGRES_USER}
            - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
        ports:
            - "5432:5432"
volumes:
    static_volume:
```

Created folder `db_backup` that will contain Postgres database backups, and transfer Postgres environment variables.

After configuring the `docker-compose.yml` file, it's necessary to build & startup containers:

```sh
$ docker-compose build
$ docker-compose up
```

#### Schedule backups

Step 1. Create a bash script `./scripts/db/postgres_backup.sh` that will backup db to `db_backup` folder

```sh
#!/bin/bash

docker exec -i postgres sh -c "pg_dump -U postgres web-app | gzip > /db_backup/dump_`date +%d-%m-%Y"_"%H_%M_%S`.gz"
```

Step 2. Create a bash script `./scripts/cron_job.sh` that will add cron job and restart the service

```sh
#!/bin/bash

chmod +x ./db/postgres_backup.sh
mkdir /var/log/postgres/
(crontab -l && echo "0 */6 * * * /home/ubuntu/exadel-final-project/scripts/db/postgres_backup.sh >> /var/log/postgres/backup_postgres.txt 2>&1") | crontab -
systemctl restart cron.service
```

### Web GUI

![Web](./src/wagtail/img1.png)
![Admin](./src/wagtail/img2.png)