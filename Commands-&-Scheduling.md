Trail ships three Artisan commands. They're registered automatically - no setup beyond installing
the package.

## The commands

| Command | What it does |
| --- | --- |
| `trail:install` | Publishes config, assets and the agent skill, and scaffolds the dashboard gate |
| `trail:aggregate` | Recomputes the pre-computed aggregates that back the dashboard |
| `trail:prune` | Deletes events and aggregates past the retention window |

### `trail:install`

```bash
php artisan trail:install
```

Publishes `config/trail.php`, the compiled assets (`--force`) and the agent skill, then scaffolds
`app/Providers/TrailServiceProvider.php` (and registers it) so you have an obvious place to open the
dashboard gate. It does not publish migrations - those are auto-loaded. After it runs:

```bash
php artisan migrate
```

```php
// app/Providers/TrailServiceProvider.php (scaffolded for you)
use Trail\Trail\Trail;

Trail::auth(fn ($request) => $request->user()?->isAdmin() ?? false);
```

### `trail:aggregate`

```bash
php artisan trail:aggregate --period=day --since="2 days"
```

Rolls raw events up into the `trail_aggregates` table (count, unique subjects, summed value) per
bucket. `--period` is `hour|day|week|month` (default `day`); `--since` is how far back to recompute
(default `2 days`). It's idempotent - re-running it updates existing buckets via upsert.

The window always covers whole buckets: it starts at the beginning of the bucket that holds
`now - since` and ends at the end of the current one. With `--period=day --since="2 days"` at 12:00,
the oldest day is recomputed from its midnight, so its stored count is never replaced by a partial
one. Events are read in chunks, so a large window does not load every event into memory at once.

### `trail:prune`

```bash
php artisan trail:prune
```

Deletes events older than `retention.events_days` and aggregates older than
`retention.aggregates_days` (see [[Configuration]]).

### `php artisan about`

Trail adds its own section to Laravel's `about` command, so you can check how it is configured in
an environment without opening `config/trail.php`:

```bash
php artisan about --only=trail
```

It shows the installed version, the recorder (`sync|queue|ingest`), the database connection, the
dashboard path, whether the JSON API, page-view tracking and the Dashboard MCP are on, whether an MCP
token is configured (only ever "set" / "not set", never the value) and the event retention window.

## Scheduling

You don't wire these up - Trail auto-registers them on the scheduler: `trail:aggregate` hourly and
`trail:prune` daily, both with `onOneServer()` and `withoutOverlapping()` so an app that runs the
scheduler on several servers does not run them twice at once. Both need a cache store that supports
atomic locks (redis, database, memcached, dynamodb, file or array). Toggle either off in config:

```php
// config/trail.php
'schedule' => [
    'aggregate' => true,
    'prune'     => true,
],
```

You only need the scheduler itself running in production:

```
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

Prefer to manage the timing yourself? Set both to `false` and register the commands in
`routes/console.php` as usual.
