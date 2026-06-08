## Requirements

- PHP 8.3+
- Laravel 11, 12 or 13

## Install

Trail isn't on Packagist yet. Register the VCS repository, then require the package:

```bash
composer config repositories.aqu1les/laravel-trail vcs https://github.com/aqu1les/laravel-trail.git
composer require aqu1les/laravel-trail -W
php artisan migrate
```

The `-W` flag lets Composer update dependencies as needed to satisfy requirements.

Trail's migrations are auto-loaded, so `migrate` creates the `trail_events` and `trail_aggregates` tables with no publish step. The service provider auto-registers the routes, the `Trail` facade, and the maintenance schedule. There's nothing to add to `config/app.php`.

## Guided install (optional)

`trail:install` publishes the config, assets and agent skill, and scaffolds the dashboard gate at `app/Providers/TrailServiceProvider.php`:

```bash
php artisan trail:install
```

## Publish the config (optional)

The defaults work out of the box. Publish the config when you want to change the recorder, the dashboard path, the actor model, privacy, or retention:

```bash
php artisan vendor:publish --tag="trail-config"
```

This drops `config/trail.php` into your app. See [[Configuration]] for every option.

## Own the migrations (optional)

Auto-loading is enough for most apps. Publish the migrations only if you want to edit them - once published, your copies run and the bundled ones are skipped:

```bash
php artisan vendor:publish --tag="trail-migrations"
php artisan migrate
```

## Publish the design-system source (optional)

Only needed if you're building the dashboard styles into your own Tailwind v4 pipeline or retheming the tokens. See [[Theming & Design System]].

```bash
php artisan vendor:publish --tag="trail-styles"
```

## Next

You're ready. Head to [[Quick Start]].
