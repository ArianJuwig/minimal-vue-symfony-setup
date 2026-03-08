# Minimal Symfony7 & Vue3 Setup

A Symfony 7.4 backend with a Vue 3 SPA frontend. Symfony serves a single Twig template that mounts the Vue app — all UI logic lives in `assets/`.

## Requirements

- Docker & Docker Compose

## Getting Started

```bash
docker compose up -d
```

This starts:
| Service | Description | URL |
|---------|-------------|-----|
| `nginx` | Web server | http://localhost:8080 |
| `php` | PHP-FPM (Symfony) | — |
| `database` | MySQL 8.0 | localhost:3306 |
| `node` | Webpack watcher | — |
| `mailer` | Mailpit (SMTP) | http://localhost:8025 |

The `node` service automatically runs `npm install` and starts the Webpack watcher on startup.

## Development

### PHP dependencies

```bash
composer install
```

### Frontend assets

```bash
npm install
npm run watch       # watch mode
npm run dev         # one-time dev build
npm run build       # production build
```

### Database

```bash
# Run pending migrations
docker compose exec php bin/console doctrine:migrations:migrate

# Generate a migration after changing entities
docker compose exec php bin/console doctrine:migrations:diff
```

### Symfony console

```bash
docker compose exec php bin/console <command>
```

## Running Tests

```bash
# All tests
php bin/phpunit

# Single file
php bin/phpunit tests/path/to/FooTest.php

# Single method
php bin/phpunit --filter testMethodName tests/path/to/FooTest.php
```

Tests run against a separate `_test`-suffixed database.

## Environment

Copy `.env` values to a local `.env.local` for overrides (not committed). Key variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `mysql://symfony:symfony@database:3306/symfony` | Doctrine connection |
| `MESSENGER_TRANSPORT_DSN` | `doctrine://default?auto_setup=0` | Messenger transport |
| `MAILER_DSN` | `null://null` | Mailer transport |
| `APP_ENV` | `dev` | Application environment |
