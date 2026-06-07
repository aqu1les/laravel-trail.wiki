## Requirements

- PHP 8.3+
- Laravel 11, 12 or 13

## Install

```bash
composer require aqu1les/laravel-trail
```

The service provider auto-registers itself, the routes, and the `Trail` facade. There's nothing to add to `config/app.php`.

## Publish and run the migration

Trail stores events in a `trail_events` table. Publish the migration and run it:

```bash
php artisan vendor:publish --tag="trail-migrations"
php artisan migrate
```

## Publish the config (optional)

The defaults work out of the box. Publish the config when you want to change the recorder, the dashboard path, the actor model, privacy, or retention:

```bash
php artisan vendor:publish --tag="trail-config"
```

This drops `config/trail.php` into your app. See [[Configuration]] for every option.

## Publish the design-system source (optional)

Only needed if you're building the dashboard styles into your own Tailwind v4 pipeline or retheming the tokens. See [[Theming & Design System]].

```bash
php artisan vendor:publish --tag="trail-styles"
```

## Next

You're ready. Head to [[Quick Start]].
