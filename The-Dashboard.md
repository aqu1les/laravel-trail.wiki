Trail auto-registers its routes under `/trail` (configurable via `trail.path`). Two things are live today: the **JSON API** and the **design-system showcase**.

## What's live

| Route | What it serves |
| --- | --- |
| `GET /trail` | The design-system showcase - a navigable page proving the token layer and `.trail-*` components render inside the package |
| `GET /trail/trail.css` | The concatenated design-system stylesheet (served so the panel renders without `vendor:publish`) |
| `GET /trail/api/events` | Paginated events, newest first |
| `GET /trail/api/metrics` | Totals, unique actors, top events, time series |
| `GET /trail/api/funnel` | Conversion through an ordered sequence of events |

The API is fully documented in [[JSON API Reference]]. The showcase and its tokens are in [[Theming & Design System]].

## The visual screens - Coming soon

The data screens - Overview, Events explorer, Funnels, Subject timeline - aren't built yet. The `/trail` route currently renders the design-system showcase that those screens will be assembled on top of. The JSON API that will feed them is already live, so you can build against it today. See [[Roadmap & Status]].

## Locking it down

The dashboard sits behind a gate. By default it only opens in your `local` environment. Define who else gets in by registering a callback from a service provider's `boot()`:

```php
use Trail\Trail\Trail;

Trail::auth(fn ($request) => $request->user()?->isAdmin() ?? false);
```

Same idea as Horizon and Telescope. The callback receives the request and returns a boolean. If the gate says no, the request gets a **403** - this covers the showcase, the stylesheet route, and every API endpoint under `/trail`.

When no callback is registered, the gate falls back to "allow only in `local`."

## Path and middleware

Both are configurable:

```php
// config/trail.php
'path'       => env('TRAIL_PATH', 'trail'), // URL prefix
'middleware' => ['web'],                     // applied before the auth gate
```

Change `path` to mount the dashboard somewhere else; the API routes follow it (`/<path>/api/*`). The `Authorize` gate is always appended to your middleware stack.
