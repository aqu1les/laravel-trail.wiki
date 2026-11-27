Capture events straight from the browser, Amplitude-style. A plain `composer require` already
ships the ingestion endpoint; a publishable TypeScript client gives you a batched, queue-safe way
to send events. Same-origin only for now (the client and your app share a domain, session, and CSRF).

## How it works

```
Vue/JS component
  -> client.track('chat.message_sent', { thread_id: 42 })
  -> in-memory buffer
  -> flush (size / interval / sendBeacon on page hide)
  -> POST /trail/api/ingest  (session + CSRF, same-origin)
  -> server resolves the subject + captures context, then records each event
  -> the events land like any Trail::track() call and show up on the dashboard
```

Two buffers keep things calm: the client batches in memory, and the server can route accepted
events through the `ingest` recorder, so you never get one queue job per click.

## Publish the client

```bash
php artisan vendor:publish --tag=trail-js
```

This copies the client into `resources/js/vendor/trail/`. There is no npm package yet - the published
files are the client. Re-run with `--force` after upgrading the package.

```ts
import { createTrail } from '@/vendor/trail';

const client = createTrail();
client.track('chat.message_sent', { thread_id: 42 });
client.track('order.placed', { plan: 'pro' }, 49.0); // optional numeric value
```

`useTrail()` returns the same client as a singleton, handy inside Vue components:

```ts
import { useTrail } from '@/vendor/trail';

const trail = useTrail();
trail.track('button.clicked', { id: 'cta-hero' });
```

### Client options

```ts
createTrail({
  endpoint: '/trail/api/ingest', // override if you remap the route
  flushAt: 20,                   // flush after N buffered events
  flushInterval: 5000,           // flush every N ms
  maxBufferSize: 1000,           // hard cap; oldest events drop beyond it
  maxBatch: 50,                  // events per request; keep <= trail.browser.max_batch
  autoPageViews: false,          // emit a page-view on Inertia navigations
  pageViewEvent: 'page.viewed',
  router,                        // the Inertia router, required for autoPageViews
});
```

Flushing happens on three triggers: the buffer reaching `flushAt`, the `flushInterval` timer, and
page hide (`visibilitychange` to hidden, `pagehide`) via `navigator.sendBeacon`, so the last events
survive a tab close. Each request carries at most `maxBatch` events; a larger buffer goes out in
several requests. A flush that fails on the network, with a `5xx`, `408`, or `429` keeps its events
for the next attempt, bounded by `maxBufferSize`. A batch the server rejects for good (`413`, `422`,
`403`) is dropped, so one bad batch cannot block the queue. CSRF is automatic: the `X-XSRF-TOKEN` header on normal flushes, and a `_token`
field in the beacon body on unload (Laravel's `VerifyCsrfToken` accepts both).

## The endpoint

`POST /trail/api/ingest` accepts a batch:

```json
{
  "events": [
    {
      "name": "chat.message_sent",
      "properties": { "thread_id": 42 },
      "value": 1.0,
      "occurred_at": "2026-06-14T12:00:00.000Z",
      "session_id": "anon-abc123"
    }
  ]
}
```

- **`name`** is required. `properties`, `value`, `occurred_at`, and `session_id` are optional.
- **`occurred_at`** is the browser timestamp, so batching or offline use does not skew timing. The
  server clamps timestamps that are far in the future or absurdly old back to "now".
- **`session_id`** is a stable anonymous id the client keeps in `localStorage`. Absent, the server
  falls back to the Laravel session id. At most 255 characters.
- **`value`** must fit the `decimal(20, 4)` column: its absolute value stays below `1e16`.
- **`properties`** is capped by `browser.max_properties_bytes` (JSON-encoded size, default 8 KB)
  and `browser.max_properties_depth` (nesting, default 5).

The server owns identity and context. It resolves the subject from your auth guard (anonymous
visitors are tied together by `session_id`) and captures url, referrer, utm, user agent, and an
anonymized IP per your [[Privacy]] config. The browser only sends the event name, your properties,
an optional value, and a timestamp.

> Keep PII out of `properties`. They are developer-controlled and stored as-is.

Responses: `202` with `{ "accepted": N }` on success, `413` when the body exceeds
`browser.max_payload_bytes` (default 64 KB), `422` for a malformed batch or one larger than
`browser.max_batch`, `429` when rate limited. Individually invalid events in an otherwise valid
batch (bad name, oversized `session_id`, out-of-range `value`, oversized or too-deep `properties`)
are skipped, not fatal - a single bad event never fails the request, and none of them reach the
queue as a job doomed to fail.

## Read vs write access

Reading data and emitting events are separate concerns, so they have separate gates.

```php
use Trail\Trail\Trail;

Trail::auth(fn ($request) => $request->user()?->isAdmin() ?? false); // view dashboard + read API
Trail::ingestUsing(fn ($request) => $request->user() !== null);      // optional: restrict who can emit
```

- **`Trail::auth`** is the view gate: dashboard and the read API. Default: local environment only.
- **`Trail::ingestUsing`** is the write gate: `POST /api/ingest`. Default: allow, including anonymous,
  since that is what makes browser capture work out of the box. Writes stay protected by CSRF,
  same-origin, rate limiting, and server-side subject resolution. Tighten it whenever you need to.

Applying the dashboard gate to `/api/ingest` would silently block all browser capture in production
(end users do not pass an admin gate), which is exactly why the two gates are distinct.

## Config

```php
'register_routes' => env('TRAIL_ROUTES', true),

'api' => [
    'enabled' => env('TRAIL_API', true),
],

'browser' => [
    'enabled'        => env('TRAIL_BROWSER', true),
    'recorder'       => null,      // null = the global recorder; recommended 'ingest'
    'max_batch'      => 50,
    'max_payload_bytes'    => 65536, // larger request bodies get 413
    'max_properties_bytes' => 8192,  // JSON-encoded size of one event's properties
    'max_properties_depth' => 5,     // nesting depth of one event's properties
    'rate_limit'     => '120,1',   // attempts,minutes per user / session / IP
    'allowed_events' => null,      // optional name allowlist (null = allow any)
],
```

- **`api.enabled`** - master switch for the read + write API. `false` removes the whole API layer.
- **`browser.enabled`** - finer gate for just the write endpoint. `false` keeps the read API but
  stops browser writes.
- **`browser.recorder`** - which recorder accepted events route through. `null` uses the global
  `trail.recorder`; `'ingest'` is recommended for high volume (see [[Recording Modes]]).
- **`browser.allowed_events`** - an optional allowlist that drops any event whose name is not in the
  list, guarding event-name cardinality from the browser.

## Route customization

Trail registers its routes for you. To take over (custom prefix, middleware, or domain), set
`register_routes` to `false` and call `Trail::routes()` inside your own group:

```php
use Trail\Trail\Facades\Trail;

Route::domain('admin.example.com')->middleware(['web', 'auth'])->group(function () {
    Trail::routes();
});
```

`Trail::routes()` still honors `api.enabled` / `browser.enabled` and both gates.

## Page views: pick one source

If you enable the server-side `page_views` auto-capture (see [[Configuration]]), do not also turn on
the client's `autoPageViews`. See [[Navigation-Tracking]] for what counts as a Navigation, the
override, and the known limitations of each source.

## Migrating from Amplitude

The client drops into an existing analytics abstraction. If your app routes events through an
`emit(event, data?)` interface, adapt it in a couple of lines:

```ts
// resources/js/App/Analytics/trail.ts
import { createTrail } from '@/vendor/trail';

const client = createTrail();

export const trail = {
  emit: (event: string, data: Record<string, unknown> = {}) => client.track(event, data),
};
```

Run Trail alongside Amplitude during the migration, then remove Amplitude once you trust the data.
