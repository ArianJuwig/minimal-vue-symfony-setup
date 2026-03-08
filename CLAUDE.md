# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A Symfony 7.4 backend with a Vue 3 SPA frontend. Symfony serves a single Twig template (`templates/base.html.twig`) that mounts the Vue app at `#app`. All frontend logic lives in `assets/`.

## Environment

The app runs via Docker Compose. Services:
- `php` — PHP-FPM (Symfony app), port not exposed directly
- `nginx` — web server at `http://localhost:8080`
- `database` — MySQL 8.0 at port 3306
- `node` — runs `npm install && npm run dev --watch` automatically
- `mailer` — Mailpit (SMTP at 1025, UI at 8025) via `compose.override.yaml`

Start everything: `docker compose up -d`

## Commands

### PHP / Symfony
```bash
# Install PHP dependencies
composer install

# Symfony console (inside Docker)
docker compose exec php bin/console <command>

# Clear cache
docker compose exec php bin/console cache:clear

# Run database migrations
docker compose exec php bin/console doctrine:migrations:migrate

# Generate a new migration after entity changes
docker compose exec php bin/console doctrine:migrations:diff

# Create new entity/controller/etc.
docker compose exec php bin/console make:<type>
```

### Frontend (Webpack Encore + Vue 3)
```bash
npm install
npm run dev          # one-time dev build
npm run watch        # watch mode
npm run build        # production build
npm run dev-server   # webpack dev server
```

Assets entry point: `assets/app.js` → compiled to `public/build/`.

### Tests
```bash
# Run all tests
php bin/phpunit

# Run a single test file
php bin/phpunit tests/path/to/FooTest.php

# Run a single test method
php bin/phpunit --filter testMethodName tests/path/to/FooTest.php
```
Tests use a separate `_test` database suffix (configured in `config/packages/doctrine.yaml`).

## Architecture

- `src/` — PHP source (PSR-4 `App\` namespace). Autowiring/autoconfiguration enabled for all classes.
- `src/Entity/` — Doctrine ORM entities (attribute mapping)
- `src/Controller/` — Symfony controllers
- `src/Repository/` — Doctrine repositories
- `assets/` — Vue 3 SPA. `app.js` bootstraps Vue; Vue components go in `assets/components/`.
- `config/packages/` — Symfony bundle configuration per package
- `migrations/` — Doctrine migration files
- `templates/base.html.twig` — the only Twig template; loads Encore bundles and mounts `#app`

## Key Configuration

- **Database**: MySQL via `DATABASE_URL` env var (default: `mysql://symfony:symfony@database:3306/symfony`)
- **Messenger**: Uses Doctrine transport by default (`doctrine://default?auto_setup=0`)
- **Frontend**: Webpack Encore with Vue loader, Sass, and Babel/core-js polyfills
- **Environment files**: `.env` (committed defaults), `.env.local` (local overrides, not committed)
