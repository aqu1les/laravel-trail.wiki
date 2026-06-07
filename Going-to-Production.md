Recording an event works the moment you install Trail and add the trait. Getting it running
*well* in production takes a few more deliberate steps - the defaults favour performance, which
means they expect some infrastructure.

## Checklist

1. **Install and migrate.** Migrations are auto-loaded, so this is all it takes:

   ```bash
   composer require aqu1les/laravel-trail
   php artisan migrate
   ```

2. **Add the trait** to whatever you track.

   ```php
   use Trail\Trail\Concerns\HasTrail;

   class User extends Authenticatable
   {
       use HasTrail;
   }
   ```

3. **Run a queue worker.** The default recorder is `queue` - events are dispatched as jobs and do
   nothing until a worker processes them.

   ```bash
   php artisan queue:work
   ```

   Don't run workers? Either start one, or switch the recorder (`TRAIL_RECORDER=sync` writes in the
   request; `ingest` batches - see [[Recording Modes]]). `sync` is the simplest but adds latency to
   every tracked request, so it's not recommended for hot paths.

4. **Provision Redis if you use `ingest`.** The default ingest buffer is `redis`. Without a Redis
   connection, set `TRAIL_INGEST_BUFFER=memory`.

5. **Protect the dashboard.** The auth gate only opens in `local` by default - in production you get
   a 403 until you define who's allowed. `php artisan trail:install` scaffolds
   `app/Providers/TrailServiceProvider.php` for exactly this:

   ```php
   // app/Providers/TrailServiceProvider.php
   use Trail\Trail\Trail;

   Trail::auth(fn ($request) => $request->user()?->isAdmin() ?? false);
   ```

6. **Make sure the scheduler runs.** Aggregation (`trail:aggregate`, hourly) and pruning
   (`trail:prune`, daily) are auto-registered - you don't wire them up. You only need the scheduler
   itself running:

   ```
   * * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
   ```

   Toggle either job via `config('trail.schedule')`. See [[Commands & Scheduling]].

## Why the defaults need infrastructure

`queue` + `ingest:redis` are the defaults because writing tracking data inside the request - the
`sync` path - adds latency to every user action and can slow the app under load. Deferring the write
(queue) or batching it (ingest) keeps the request fast. The trade-off is that you run a worker
and/or Redis. If you'd rather trade speed for zero infrastructure, set `TRAIL_RECORDER=sync`.
