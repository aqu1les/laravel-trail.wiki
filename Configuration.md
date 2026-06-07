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

How events are written: `sync`, `queue`, or `ingest`. See [[Recording Modes]]. `ingest` is **Coming soon** — use `sync` or `queue` today.

## `queue`

```php
'queue' => [
    'connection' => env('TRAIL_QUEUE_CONNECTION'),
    'queue'      => env('TRAIL_QUEUE', 'default'),
],
```

Which queue connection and queue name the `queue` recorder dispatches to. `null` connection = your default. Only relevant when `recorder` is `queue`.

## `ingest` — Coming soon

```php
'ingest' => [
    'buffer'         => env('TRAIL_INGEST_BUFFER', 'redis'),
    'flush_at'       => 100,
    'flush_interval' => 5,
],
```

Settings for the batched ingest recorder: which buffer to use, how many events trigger a flush, and the max seconds between flushes. These are read by the `ingest` driver, which isn't shipped yet — see [[Roadmap & Status]].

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

- **`page_views`** — automatic page-view tracking. Off by default. The middleware that powers it is **Coming soon** — flipping this to `true` doesn't track page views yet.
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

How long to keep raw events and pre-computed aggregates, in days. These values are read by the pruning command — which is **Coming soon**. Today they declare intent; nothing deletes data automatically yet. See [[Roadmap & Status]].
