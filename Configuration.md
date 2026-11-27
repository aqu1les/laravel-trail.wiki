Publish the config to tune Trail:

```bash
php artisan vendor:publish --tag="trail-config"
```

This drops `config/trail.php` into your app. Because the file is published into your codebase, you override values by editing it directly - no environment variables required for things like the subject model. The `env()` defaults are there for values that genuinely vary by deploy.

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
(default, buffers across requests - needs a Redis connection) or `memory` (per-request).
**`flush_at`** is how many buffered events trigger a bulk insert. (`flush_interval` is reserved for a
future time-based flush.) Only relevant when `recorder` is `ingest` - see [[Recording Modes]].

## `subject`

```php
'subject' => [
    'resolver' => fn () => auth()->user(),
    'model'    => 'App\Models\User',
],
```

- **`resolver`** - how Trail discovers the actor when `track()` is called without `for()`. Any callable returning an Eloquent model (or `null`).
- **`model`** - the model treated as the "default" actor for screens that list actors.

See [[Polymorphic Actors]].

## `path` and `middleware`

```php
'path'       => env('TRAIL_PATH', 'trail'),
'middleware' => ['web'],
```

- **`path`** - the URL prefix the dashboard and API mount under. API routes follow it (`/<path>/api/*`).
- **`middleware`** - the middleware stack applied to every Trail route. On top of this, Trail adds its
  `Authorize` gate per route: the `view` gate (`Trail::auth`) on the dashboard and read API, and the
  `ingest` gate (`Trail::ingestUsing`) on the browser write endpoint. See [[Browser Tracking]].

See [[The Dashboard]].

## `register_routes`

```php
'register_routes' => env('TRAIL_ROUTES', true),
```

Whether Trail registers its routes automatically. Set it to `false` to take over registration
yourself - call `Trail::routes()` inside your own route group to control the prefix, middleware, and
domain (Horizon/Pulse pattern). See [[Browser Tracking]] for an example.

## `api`

```php
'api' => [
    'enabled' => env('TRAIL_API', true),
],
```

Master switch for the JSON API (both the read endpoints and the browser write endpoint). Set
`enabled` to `false` to remove the whole API layer and keep only the dashboard screens.

## `browser`

```php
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

Settings for browser/SPA event capture via `POST /<path>/api/ingest`. See [[Browser Tracking]].

- **`enabled`** - a finer gate than `api.enabled`: `false` keeps the read API but stops browser
  writes.
- **`recorder`** - which recorder accepted events route through. `null` uses `trail.recorder`;
  `'ingest'` is recommended for high volume - see [[Recording Modes]].
- **`max_batch`** - the most events accepted in a single request.
- **`max_payload_bytes`** - the largest request body accepted; anything bigger is rejected with
  `413` before it is parsed.
- **`max_properties_bytes`** / **`max_properties_depth`** - caps on one event's `properties`
  (JSON-encoded size, nesting depth). An event over either cap is skipped.
- **`rate_limit`** - `"attempts,minutes"`, keyed by authenticated user, else session, else IP.
- **`allowed_events`** - an optional allowlist; events whose name is not in it are dropped. `null`
  allows any name.

## `auto_track`

```php
'auto_track' => [
    'page_views' => false,
    'event_name' => 'page.viewed',
    'ignore'     => ['trail*', 'horizon*', 'telescope*', 'livewire*', '_debugbar*'],
],
```

- **`page_views`** - automatic page-view tracking. Off by default. Set it to `true` and Trail pushes
  its `TrackPageView` middleware onto the `web` group, recording an event per Navigation (see
  [[Navigation-Tracking]]) (respecting the `ignore` list). Each event carries a `path` property, plus
  a `route` property with the matched route name when the route is named (omitted for unnamed
  routes). The request URL, method, and referrer are already captured as context, so they are not
  duplicated here.
- **`event_name`** - the event name the `TrackPageView` middleware records. Defaults to `page.viewed`.
  The Timeline and Events dashboard screens read this value to power the page-view hide toggle - change
  it here and the toggle follows automatically.
- **`ignore`** - URL patterns excluded from automatic capture, so Trail never tracks its own dashboard
  or your debug tooling. It applies even when you register an override closure via
  `Trail::trackPageViewsUsing()` - see [[Navigation-Tracking]].

If you published the config before this key was added, you do not need to re-publish. Trail deep-merges
package defaults under your published file, so `event_name` is available automatically with its default
value. Edit it only when you want a different name.

## `privacy`

```php
'privacy' => [
    'anonymize_ip'     => true,
    'store_ip'         => false,
    'store_user_agent' => true,
],
```

- **`anonymize_ip`** - mask the last octet (IPv4) / last blocks (IPv6) before storing. On by default.
- **`store_ip`** - whether to store the IP at all. Off by default; nothing is stored unless you opt in.
- **`store_user_agent`** - whether to store the user agent string.

See [[Privacy]].

## `console`

```php
'console' => [
    'capture_hostname'          => true,
    'capture_pid'               => true,
    'capture_command'           => true,
    'capture_command_arguments' => false,
    'capture_server_ip'         => false,
],
```

Attributes captured when events are tracked from Artisan commands or queue workers.

- **`capture_hostname`** - machine hostname via `gethostname()`. On by default.
- **`capture_pid`** - process ID of the worker/command. On by default.
- **`capture_command`** - the Artisan command name (e.g. `queue:work`), without arguments. On by default.
- **`capture_command_arguments`** - arguments passed to the command (e.g. `--queue=default`). Off by default - arguments can contain sensitive values.
- **`capture_server_ip`** - IP address of the machine. Off by default.

## `context_capture`

```php
'context_capture' => \App\Support\MyContextCapture::class,
```

Swaps the class Trail uses to build context for both HTTP requests and console commands. The class
must implement `Trail\Trail\Contracts\ContextCaptureContract`.

The built-in `ContextCapture` automatically extracts UTM parameters (`utm_source`, `utm_medium`,
`utm_campaign`, `utm_term`, `utm_content`) as flat context keys when they are present in the
query string. This applies to every HTTP-context event, including `page.viewed` and any other
event tracked during a request. Keys are omitted when the corresponding parameter is absent.

```php
use Trail\Trail\Contracts\ContextCaptureContract;
use Illuminate\Http\Request;

class MyContextCapture implements ContextCaptureContract
{
    public function fromRequest(Request $request): array
    {
        return ['url' => $request->fullUrl()];
    }

    public function fromConsole(): array
    {
        return ['hostname' => gethostname()];
    }
}
```

If you only want to tweak one method, extend the built-in class and override what you need:

```php
use Trail\Trail\Support\ContextCapture;

class MyContextCapture extends ContextCapture
{
    protected function resolveHostname(): ?string
    {
        return 'worker-' . gethostname();
    }
}
```

Register it in your `AppServiceProvider` or set `trail.context_capture` to the class name.

Defaults to `Trail\Trail\Support\ContextCapture`.

## `branding`

```php
'branding' => [
    'footer_view' => 'trail::partials.sidebar-footer',
    'back_url'    => env('TRAIL_BACK_URL'),
    'back_label'  => 'Voltar ao app',
],
```

Controls the dashboard sidebar footer.

- `footer_view` - the Blade view rendered at the bottom of the sidebar. The default
  footer shows the authenticated user (initials, name, email), a theme toggle, and the
  optional back link. Point this at your own view, or publish and edit the bundled one -
  see [[Theming & Design System]].
- `back_url` - the target for the "back to your app" link. When it is `null` (the default,
  unless you set `TRAIL_BACK_URL`), the link is hidden entirely.
- `back_label` - the text for that link.

## `retention`

```php
'retention' => [
    'events_days'     => env('TRAIL_RETENTION_DAYS', 90),
    'aggregates_days' => 730,
],
```

How long to keep raw events and pre-computed aggregates, in days. The `trail:prune` command reads
these and deletes anything older. Schedule it to enforce the window - see [[Commands & Scheduling]].
