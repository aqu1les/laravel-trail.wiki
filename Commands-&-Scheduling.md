Trail ships three Artisan commands. They're registered automatically — no setup beyond installing
the package.

## The commands

| Command | What it does |
| --- | --- |
| `trail:install` | Publishes the config, migrations and assets in one step |
| `trail:aggregate` | Recomputes the pre-computed aggregates that back the dashboard |
| `trail:prune` | Deletes events and aggregates past the retention window |

### `trail:install`

```bash
php artisan trail:install
```

Publishes `config/trail.php`, the migrations, and the compiled assets (`--force`). After it runs,
apply the migrations and protect the dashboard:

```bash
php artisan migrate
```

```php
// AppServiceProvider::boot()
use Trail\Trail\Trail;

Trail::auth(fn ($request) => $request->user()?->isAdmin() ?? false);
```

### `trail:aggregate`

```bash
php artisan trail:aggregate --period=day --since="2 days"
```

Rolls raw events up into the `trail_aggregates` table (count, unique subjects, summed value) per
bucket. `--period` is `hour|day|week|month` (default `day`); `--since` is how far back to recompute
(default `2 days`). It's idempotent — re-running it updates existing buckets via upsert.

### `trail:prune`

```bash
php artisan trail:prune
```

Deletes events older than `retention.events_days` and aggregates older than
`retention.aggregates_days` (see [[Configuration]]).

## Scheduling

Run aggregation hourly and pruning daily:

```php
// routes/console.php (Laravel 11+)
use Illuminate\Support\Facades\Schedule;

Schedule::command('trail:aggregate')->hourly();
Schedule::command('trail:prune')->daily();
```

Make sure the scheduler itself is running in production:

```
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```
