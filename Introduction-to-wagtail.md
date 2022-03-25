## Wagtail

![Banner](https://twilio-cms-prod.s3.amazonaws.com/original_images/django-dark.png)

### What is it

Wagtail is an open source content management system built on Django, with a strong community and commercial support. It's focused on user experience, and offers precise control for designers and developers.

### Features

- A fast, attractive interface for authors
- Complete control over front-end design and structure
- Scales to millions of pages and thousands of editors
- Fast out of the box, cache-friendly when you need it
- Content API for 'headless' sites with de-coupled front-end
- Runs on a Raspberry Pi or a multi-datacenter cloud platform
- StreamField encourages flexible content without compromising structure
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

For configuring, setupping application & deploying into docker container, following decision was made:

- using `postgresql` as a main database
- using `nginx` as a proxy with forward to web app
- using `gunicorn` as a wsgi server
- using `ssl` connection(self-signed)
- using `cron job` for scheduling backup a database

#### Postgresql 

To start using postgresql it is necessary to create a service in the `docker-compose.yml` file:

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
- `image` - using official docker image
- `volumes` - created folder db_backup will store backups files
- `env_file` - file that stores sensitive data 
- `environment` - transfer environment variables to container

#### Wagtail

In order to configure and run the application, there are several steps to follow. 

Step 1. Changing Dockerfile

The most important parts is:
- creating user - `wagtail` that will have access to the `/vol/*`, `/app`
- copping app files into docker container `/app`
- creating new folders inside docker container `/vol/web/static` & `/vol/web/media` it's necessary to store all static & media files that will shared with nginx. 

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

In file `base.py` should setup database connection:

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
In this example used `os.environ.get` this means that the application will use the environment variables previously passed in the docker-compose file.

After setupping database needed configure static & media files:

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

In the `STATIC_ROOT` & `MEDIA_ROOT` constants stored full path to folder that was created with Dockerfile

In the file `dev.py` should grep SECRET_KEY and put it into .env file

```py
...
# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = os.environ.get("DJ_SECRET_KEY")
```

#### Nginx

...

### Web GUI

...
