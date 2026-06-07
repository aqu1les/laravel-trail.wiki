A *recorder* decides how an event is written. Set the default in config and override per call when it matters.

```php
// config/trail.php
'recorder' => env('TRAIL_RECORDER', 'queue'), // sync | queue | ingest
```

## The modes

- **`sync`** — writes the event during the request. Simplest, adds a little latency. Great for local dev and events you can't afford to lose.
- **`queue`** — dispatches a job and moves on. Negligible request overhead, but needs a queue worker running. The recommended default.
- **`ingest`** — buffers events and flushes them in a single batch insert for high volume. See below.

## Overriding per call

Any of the modes can be forced for a single event, ignoring the global default:

```php
Trail::sync()->track('payment.captured');   // must not be lost — write now
Trail::queue()->track('page.scrolled');      // high volume — defer it
```

## Queue configuration

When the recorder is `queue`, the write is dispatched as a job. Point it at a specific connection and queue if you want to isolate it:

```php
// config/trail.php
'queue' => [
    'connection' => env('TRAIL_QUEUE_CONNECTION'), // null = default
    'queue'      => env('TRAIL_QUEUE', 'default'),
],
```

A worker has to be running for queued events to land:

```bash
php artisan queue:work
```

In `queue` mode, `track()` returns `null` — the model doesn't exist yet when the call returns. Use `sync()` if you need the created `TrailEvent` back.

## Custom recorders

Recorders go through a Laravel `Manager`, so adding your own is a one-liner. Register it from a service provider's `boot()`:

```php
app(\Trail\Trail\RecorderManager::class)->extend('bigquery', fn ($app) => new BigQueryRecorder());
```

Your recorder receives the event payload array and is responsible for persisting it. Once registered, select it like any built-in mode — set `'recorder' => 'bigquery'` in config, or call a custom path in your own code.

## `ingest` — batched buffer

`ingest` accumulates events in a buffer and writes them all at once with a single bulk insert,
Pulse-style. It's the right choice for very high event volume, where one insert per event would
hammer the database.

```php
// config/trail.php
'recorder' => 'ingest',

'ingest' => [
    'buffer'   => env('TRAIL_INGEST_BUFFER', 'redis'), // redis | memory
    'flush_at' => 100,                                  // flush after N buffered events
],
```

Two buffers ship:

- **`redis`** (default) — events are pushed to a Redis list and accumulate **across requests**.
  Whenever the buffer reaches `flush_at`, that request drains it in one insert. Requires a working
  Redis connection.
- **`memory`** — buffers within the current request only and flushes at the end of it (or at
  `flush_at`). No Redis needed; good for lower volume or single long-running processes.

Either way the buffer is also flushed when the app terminates, so nothing is left behind at the end
of a request or command. Like `queue`, `ingest` does not return the created `TrailEvent`.
