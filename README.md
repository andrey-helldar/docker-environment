# Environment for Docker

## List of services

* PostgreSQL + pgAdmin
* Redis + WebUI
* Elasticsearch
* Mailpit

## Installation & Settings

```bash
git clone git@github.com:andrey-helldar/docker-environment.git dev

cd dev

docker compose up -d
```

## Start

```bash
docker compose up -d
```

## Update

```bash
docker compose pull
docker compose restart
```

For PostgreSQL 17 or earlier, set `PGSQL_VOLUME_TARGET=/var/lib/postgresql/data` in `.env` alongside `PGSQL_VERSION`.

## Credentials

By default, the following credentials are used:

```ini
PGSQL_VERSION = 19
ELK_VERSION = 9.1.5

DB_DATABASE = default
DB_USERNAME = dev
DB_PASSWORD = dev

REDIS_WEBUI_CONNECT_HOST = redis
REDIS_WEBUI_CONNECT_PORT = 6379
REDIS_WEBUI_PORT = 9987

PGADMIN_VERSION = latest
PGADMIN_PORT = 5050
PGADMIN_DEFAULT_EMAIL = dev@example.com
PGADMIN_DEFAULT_PASSWORD = dev

FORWARD_MAILPIT_PORT = 1025
FORWARD_MAILPIT_DASHBOARD_PORT = 8025
```
