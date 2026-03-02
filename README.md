# Innoscripta Laravel 10 Boilerplate

> A production-ready Laravel 10 starter built on lightweight Alpine Linux containers, with a full local development stack and Kubernetes deployment support.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Docker Services](#docker-services)
- [API Routes](#api-routes)
- [Database](#database)
- [Installing Packages](#installing-packages)
- [Testing](#testing)
- [Kubernetes / Helm Deployment](#kubernetes--helm-deployment)
- [Known Issues](#known-issues)
- [Roadmap](#roadmap)
- [Quick Command Reference](#quick-command-reference)

---

## Overview

This boilerplate provides a clean, Dockerized starting point for Laravel 10 applications. Alpine-based images keep container sizes minimal, and Supervisor manages long-running processes inside the app and worker containers.

---

## Tech Stack

| Service        | Image                    | Role                              |
|----------------|--------------------------|-----------------------------------|
| `app`          | `php:8.2-fpm-alpine`     | PHP-FPM application server        |
| `nginx`        | `nginx:alpine`           | Reverse proxy / web server        |
| `mysql`        | `mysql` (latest)         | Primary relational database       |
| `redis`        | `redis:alpine` (custom)  | Cache, session, and queue backend |
| `worker-local` | `php:8.2-alpine3.16`     | Background queue worker           |

**PHP Extensions:** `mysqli`, `pdo`, `pdo_mysql`, `xml`, `memcached`, `imagick`

**Key Composer Packages:**

| Package               | Version  | Purpose                   |
|-----------------------|----------|---------------------------|
| `laravel/framework`   | ^10.8    | Core framework            |
| `laravel/sanctum`     | ^3.2     | API token authentication  |
| `laravel/tinker`      | ^2.8     | Interactive REPL          |
| `guzzlehttp/guzzle`   | ^7.2     | HTTP client               |

---

## Prerequisites

- Docker Engine 20.10+
- Docker Compose v2+
- Git

---

## Getting Started

### 1. Clone and Configure

```bash
cp .env.example .env
```

Open `.env` and review the `# PORT FORWARDS` section. Adjust ports if you have local conflicts:

| Variable             | Default | Service         |
|----------------------|---------|-----------------|
| `FORWARD_NGINX_PORT` | `8022`  | Web server      |
| `FORWARD_DB_PORT`    | `3322`  | MySQL           |
| `FORWARD_REDIS_PORT` | `6322`  | Redis           |
| `FORWARD_VITE_PORT`  | `5122`  | Vite HMR        |

### 2. Build and Start

```bash
docker-compose up --build -d app nginx mysql
```

The app will be available at **http://localhost:8022**

### 3. Run Migrations

```bash
docker-compose exec app php artisan migrate
```

### 4. (Optional) Start the Queue Worker

```bash
docker-compose up -d worker-local
```

The worker handles three queues by default: `default`, `indexing`, `notifications`.

---

## Project Structure

```
.
├── app/                        # Controllers, Models, Middleware, Providers
├── bootstrap/                  # Framework bootstrapping
├── config/                     # App configuration files
├── database/
│   ├── migrations/             # Schema migration files
│   ├── factories/              # Model factories
│   └── seeders/                # Database seeders
├── dev/
│   └── docker-compose/
│       ├── mysql/              # MySQL init scripts and config
│       ├── nginx/              # Nginx virtual host config
│       ├── php/                # PHP ini and Supervisor config
│       ├── redis/              # Redis config and Dockerfile
│       └── worker-local/       # Worker Dockerfile
├── helm-chart/                 # Kubernetes Helm chart
├── public/                     # Web root (index.php, assets)
├── resources/                  # Blade views, CSS, JS source
├── routes/                     # web.php, api.php, console.php, channels.php
├── storage/                    # Logs, compiled views, uploads
├── tests/                      # PHPUnit Feature and Unit tests
├── Dockerfile                  # Main PHP-FPM app image
├── docker-compose.yml          # Full local stack definition
└── .env.example                # Environment variable template
```

---

## Environment Variables

### Application

| Variable    | Description                                          |
|-------------|------------------------------------------------------|
| `APP_NAME`  | Display name of the application                      |
| `APP_ENV`   | Environment: `local`, `staging`, `production`        |
| `APP_KEY`   | Encryption key — generate with `php artisan key:generate` |
| `APP_DEBUG` | Show detailed errors (`true` / `false`)              |
| `APP_URL`   | Base URL of the application                          |

### Database

| Variable        | Description              |
|-----------------|--------------------------|
| `DB_CONNECTION` | Driver (`mysql`)         |
| `DB_HOST`       | Database host            |
| `DB_PORT`       | Database port (`3306`)   |
| `DB_DATABASE`   | Database name            |
| `DB_USERNAME`   | Database user            |
| `DB_PASSWORD`   | Database password        |

### Redis & Queue

| Variable           | Description                                              |
|--------------------|----------------------------------------------------------|
| `REDIS_HOST`       | Redis hostname                                           |
| `REDIS_PORT`       | Redis port (default `6379`)                              |
| `QUEUE_CONNECTION` | Queue driver: `sync` (default), `redis`, `database`      |
| `CACHE_DRIVER`     | Cache backend: `file`, `redis`, `memcached`              |
| `SESSION_DRIVER`   | Session storage: `file`, `redis`, `database`             |

---

## Docker Services

### `app` — PHP-FPM
Runs PHP 8.2 FPM on Alpine with Supervisor. The project directory is volume-mounted into `/var/www`, so code changes are reflected immediately without rebuilding.

### `nginx`
HTTP entry point and reverse proxy. Config lives in `dev/docker-compose/nginx/app.conf`. Serves `public/` as the web root.

### `mysql`
Official MySQL image. SQL scripts in `dev/docker-compose/mysql/` are executed automatically on first start.

### `redis`
Custom Redis build with a hardened config and init script. Includes a health check (`redis-cli ping`).

### `worker-local`
Separate PHP Alpine container for queue processing. Build args:

| Arg              | Default                          | Description                  |
|------------------|----------------------------------|------------------------------|
| `queueTimeout`   | `30`                             | Job timeout in seconds       |
| `queueTries`     | `2`                              | Max attempts before failure  |
| `queues`         | `default,indexing,notifications` | Queues to consume            |

---

## API Routes

All routes are prefixed with `/api`.

| Method | URI         | Middleware      | Description                        |
|--------|-------------|-----------------|------------------------------------|
| `GET`  | `/api/user` | `auth:sanctum`  | Returns the authenticated user     |

Authentication uses **Laravel Sanctum**. Include a Bearer token in the `Authorization` header to access protected routes.

---

## Database

### Migrations

```bash
# Run all pending migrations
docker-compose exec app php artisan migrate

# Roll back the last batch
docker-compose exec app php artisan migrate:rollback
```

### Included Migrations

| Migration | Description |
|-----------|-------------|
| `create_users_table` | Core users table with email verification |
| `create_password_reset_tokens_table` | Password reset tokens |
| `create_failed_jobs_table` | Failed queue job storage |
| `create_personal_access_tokens_table` | Sanctum API tokens |

### Seeding

```bash
docker-compose exec app php artisan db:seed
```

---

## Installing Packages

Always run Composer **inside the container** to keep `composer.lock` in sync with the container's PHP version:

```bash
docker-compose exec -u root app /bin/sh

# Inside the container:
COMPOSER_MEMORY_LIMIT=-1 composer require vendor/package
```

> The `COMPOSER_MEMORY_LIMIT=-1` flag prevents out-of-memory errors during dependency resolution.

---

## Testing

```bash
docker-compose exec app php artisan test
```

Tests live in `tests/Feature/` and `tests/Unit/`. Configuration is in `phpunit.xml`.

---

## Kubernetes / Helm Deployment

A Helm chart is provided at `helm-chart/` and deploys two workloads:

| Deployment              | Description                          |
|-------------------------|--------------------------------------|
| `laravel-app`           | Main web application pods            |
| `laravel-app-workers`   | Background queue worker pods         |

### Default `values.yaml`

| Parameter            | Default        | Description                  |
|----------------------|----------------|------------------------------|
| `replicaCount`       | `1`            | Number of pod replicas       |
| `image.repository`   | `laravel-app`  | Container image name         |
| `image.tag`          | `latest`       | Image tag                    |
| `image.pullPolicy`   | `IfNotPresent` | Image pull policy            |
| `service.type`       | `ClusterIP`    | Kubernetes service type      |
| `service.port`       | `80`           | Exposed service port         |
| `containerPort`      | `8080`         | Container listening port     |

### Deploy

```bash
helm install laravel-app ./helm-chart

# Override values
helm install laravel-app ./helm-chart \
  --set replicaCount=3 \
  --set image.tag=v1.2.0
```

---

## Known Issues

- **Dockerfile syntax error** — a missing `&&` between `docker-php-ext-enable memcached` and `docker-php-ext-enable imagick` will cause the image build to fail. Fix before first use.
- **MySQL `MYSQL_USER` comment** — the docker-compose.yml has a stale inline comment on the `MYSQL_USER` line. Harmless but should be cleaned up.
- **Queue worker not wired up by default** — `QUEUE_CONNECTION` defaults to `sync` in `.env`, so jobs won't reach `worker-local`. Change it to `redis` or `database` to enable async processing.
- **No CI/CD pipeline** — no automated testing or deployment workflow is currently defined.

---

## Roadmap

- [ ] Add an optional seeder for the users table
- [ ] Fully connect `worker-local` so the queue works out of the box
- [ ] Add an example Job and Worker as a reference implementation
- [ ] Add a CI/CD pipeline configuration
- [ ] Extend the Helm chart with scaling examples for workers and edge nodes

---

## Quick Command Reference

| Task                  | Command                                                  |
|-----------------------|----------------------------------------------------------|
| Start core services   | `docker-compose up --build -d app nginx mysql`           |
| Start all services    | `docker-compose up -d`                                   |
| Stop all services     | `docker-compose down`                                    |
| Run migrations        | `docker-compose exec app php artisan migrate`            |
| Run tests             | `docker-compose exec app php artisan test`               |
| Open app shell        | `docker-compose exec app /bin/sh`                        |
| View app logs         | `docker-compose logs -f app`                             |
| View worker logs      | `docker-compose logs -f worker-local`                    |
| Generate app key      | `docker-compose exec app php artisan key:generate`       |
| Clear all caches      | `docker-compose exec app php artisan optimize:clear`     |
| Deploy with Helm      | `helm install laravel-app ./helm-chart`                  |
