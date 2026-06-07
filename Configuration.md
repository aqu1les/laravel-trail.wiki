Publish the config to tune Trail:

```bash
php artisan vendor:publish --tag="trail-config"
```

This drops `config/trail.php` into your app. Because the file is published into your codebase, you override values by editing it directly — no environment variables required for things like the subject model. The `env()` defaults are there for values that genuinely vary by deploy.

Here's every option.

## `connection`

```php
'connection' => env('TRAIL_DB_CONNECTION'),
```

The database connection used to store trail data. `null` means the app's default connection. Point it at a separate connection to isolate event volume from your main tables.

## `recorder`

```php
'recorder' => env('TRAIL_RECORDER', 'queue'),
```

How events are written: `sync`, `queue`, or `ingest`. See [[Recording Modes]]. Default is `queue`,
which needs a worker running (`php artisan queue:work`).

## `queue`

```php
'queue' => [
    'connection' => env('TRAIL_QUEUE_CONNECTION'),
    'queue'      => env('TRAIL_QUEUE', 'default'),
],
```

Which queue connection and queue name the `queue` recorder dispatches to. `null` connection = your default. Only relevant when `recorder` is `queue`.

## `ingest`

```php
'ingest' => [
    'buffer'         => env('TRAIL_INGEST_BUFFER', 'redis'), // redis | memory
    'flush_at'       => 100,
    'flush_interval' => 5,
],
```

Settings for the batched `ingest` recorder. **`buffer`** picks where events accumulate: `redis`
(default, buffers across requests — needs a Redis connection) or `memory` (per-request).
**`flush_at`** is how many buffered events trigger a bulk insert. (`flush_interval` is reserved for a
future time-based flush.) Only relevant when `recorder` is `ingest` — see [[Recording Modes]].

## `subject`

```php
'subject' => [
    'resolver' => fn () => auth()->user(),
    'model'    => 'App\Models\User',
],
```

- **`resolver`** — how Trail discovers the actor when `track()` is called without `for()`. Any callable returning an Eloquent model (or `null`).
- **`model`** — the model treated as the "default" actor for screens that list actors.

See [[Polymorphic Actors]].

## `path` and `middleware`

```php
'path'       => env('TRAIL_PATH', 'trail'),
'middleware' => ['web'],
```

- **`path`** — the URL prefix the dashboard and API mount under. API routes follow it (`/<path>/api/*`).
- **`middleware`** — the middleware stack applied to dashboard routes. Trail always appends its `Authorize` gate after these.

See [[The Dashboard]].

## `auto_track`

```php
'auto_track' => [
    'page_views' => false,
    'ignore'     => ['trail*', 'horizon*', 'telescope*', 'livewire*', '_debugbar*'],
],
```

- **`page_views`** — automatic page-view tracking. Off by default. Set it to `true` and Trail pushes
  its `TrackPageView` middleware onto the `web` group, recording a `page.viewed` event per GET
  request (respecting the `ignore` list).
- **`ignore`** — URL patterns excluded from automatic capture, so Trail never tracks its own dashboard or your debug tooling.

## `privacy`

```php
'privacy' => [
    'anonymize_ip'     => true,
    'store_ip'         => false,
    'store_user_agent' => true,
],
```

- **`anonymize_ip`** — mask the last octet (IPv4) / last blocks (IPv6) before storing. On by default.
- **`store_ip`** — whether to store the IP at all. Off by default; nothing is stored unless you opt in.
- **`store_user_agent`** — whether to store the user agent string.

See [[Privacy]].

## `retention`

```php
'retention' => [
    'events_days'     => env('TRAIL_RETENTION_DAYS', 90),
    'aggregates_days' => 730,
],
```

How long to keep raw events and pre-computed aggregates, in days. The `trail:prune` command reads
these and deletes anything older. Schedule it to enforce the window — see [[Commands & Scheduling]].
