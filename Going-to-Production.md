Recording an event works the moment you install Trail and add the trait. Getting it running
*well* in production takes a few more deliberate steps — the defaults favour performance, which
means they expect some infrastructure.

## Checklist

1. **Run the migration.**

   ```bash
   php artisan vendor:publish --tag="trail-migrations"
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

3. **Run a queue worker.** The default recorder is `queue` — events are dispatched as jobs and do
   nothing until a worker processes them.

   ```bash
   php artisan queue:work
   ```

   Don't run workers? Either start one, or switch the recorder (`TRAIL_RECORDER=sync` writes in the
   request; `ingest` batches — see [[Recording Modes]]). `sync` is the simplest but adds latency to
   every tracked request, so it's not recommended for hot paths.

4. **Provision Redis if you use `ingest`.** The default ingest buffer is `redis`. Without a Redis
   connection, set `TRAIL_INGEST_BUFFER=memory`.

5. **Protect the dashboard.** The auth gate only opens in `local` by default — in production you get
   a 403 until you define who's allowed:

   ```php
   // AppServiceProvider::boot()
   use Trail\Trail\Trail;

   Trail::auth(fn ($request) => $request->user()?->isAdmin() ?? false);
   ```

6. **Schedule aggregation and pruning** so the dashboard stays fast and data doesn't grow forever:

   ```php
   // routes/console.php
   use Illuminate\Support\Facades\Schedule;

   Schedule::command('trail:aggregate')->hourly();
   Schedule::command('trail:prune')->daily();
   ```

   See [[Commands & Scheduling]].

## Why the defaults need infrastructure

`queue` + `ingest:redis` are the defaults because writing tracking data inside the request — the
`sync` path — adds latency to every user action and can slow the app under load. Deferring the write
(queue) or batching it (ingest) keeps the request fast. The trade-off is that you run a worker
and/or Redis. If you'd rather trade speed for zero infrastructure, set `TRAIL_RECORDER=sync`.
