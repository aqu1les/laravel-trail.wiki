Trail ships an embedded dashboard under `/trail` (configurable via `trail.path`), in the spirit of Pulse and Telescope - dense, dark by default, server-rendered with Blade + Livewire. No build step and no `npm`: the styles are plain CSS driven by design tokens.

## The screens

Four screens are built today, all on your real tracking data.

| Route | Screen | What it shows |
| --- | --- | --- |
| `GET /trail` | **Overview** | Totals, unique actors, a time series with hour/day/week granularity, top events and most-active actors |
| `GET /trail/events` | **Events** | A filterable, live-updating stream with a payload drawer (properties, context, raw JSON) |
| `GET /trail/paths` | **Paths** | The real ordered journeys actors took after a start event, one row per actor. See [[Paths]] |
| `GET /trail/timeline` | **Subject Timeline** | Every event of a single actor, grouped by day, with inline payload expansion |
| `GET /trail/design-system` | **Design System** | The token layer and `.trail-*` components showcase |

Page-view events are hidden by default on the Events and Timeline screens, and are never part of a
path on the Paths screen; a toggle button reveals them where applicable.

In your `local` environment only, every screen also has a **demo** version under `/trail/demo/*` (`/trail/demo`, `/trail/demo/events`, `/trail/demo/paths`, `/trail/demo/timeline`) that renders sample data, so you can preview the UI before any real events land.

**Funnels** is the one screen still on the roadmap. The funnel data is already available through [[JSON API Reference]] (`GET /trail/api/funnel`) and the [[Dashboard MCP]] (`trail_funnel`); only the visual screen is pending. See [[Roadmap & Status]].

## Filters live in the URL

Every filter on the Overview, Events and Timeline screens is reflected in the query string, so a filtered view is shareable and survives a refresh. Only non-default values are written, so a clean screen stays at a bare `/trail/events`.

**Overview** (`/trail`)

| Param | Values | Meaning |
| --- | --- | --- |
| `range` | `hour`, `day`, `week` | Chart granularity and window: last 12 hours, last 7 days, or last 6 weeks. Defaults to `day`. |

**Events** (`/trail/events`)

| Param | Values | Meaning |
| --- | --- | --- |
| `since` | `today`, `7d`, `30d` | Time window. Defaults to `7d`. |
| `q` | any text | Free-text search over event name, actor and properties |
| `events[]` | event names | Show only these event names (repeatable) |
| `actor` | `subject_type\|subject_id` | Show only one actor's events |
| `page_views` | `1` | Include page-view events |

```
/trail/events?since=30d&q=checkout&events[]=order.placed&actor=App\Models\User|42
```

**Paths** (`/trail/paths`)

| Param | Values | Meaning |
| --- | --- | --- |
| `since` | `today`, `7d`, `30d` | Time window. Defaults to `7d`. |
| `start` | an event name | The cohort's start event. Defaults to the busiest event name in the window. |
| `end` | an event name | Optional terminus. Absent means "any path, however it ended". |
| `page` | a number | Pagination |

See [[Paths]] for how the cohort, truncation and empty states work.

**Subject Timeline** (`/trail/timeline`)

| Param | Values | Meaning |
| --- | --- | --- |
| `actor` | `subject_type\|subject_id` | Open a single actor's timeline directly |
| `type_filter` | a subject type | In the index (no actor selected), list only actors of this type |
| `q` | any text | In the index, search actors by name, email or ID |
| `page` | a number | Index pagination |

An unknown `since` or `range` token falls back to its default rather than erroring, so a hand-edited URL never leaves the screen in a broken state.

## Locking it down

The dashboard sits behind a gate. By default it only opens in your `local` environment. Define who else gets in by registering a callback from a service provider's `boot()`:

```php
use Trail\Trail\Trail;

Trail::auth(fn ($request) => $request->user()?->isAdmin() ?? false);
```

Same idea as Horizon and Telescope. The callback receives the request and returns a boolean. If the gate says no, the request gets a **403** - this covers every screen and every read API endpoint under `/trail`. The gate also runs on each Livewire update a screen sends (filters, live refresh, drawer), not only on the first page load, so a revoked admin cannot keep driving an already-open tab. The dashboard's CSS ships inline, so there is no separate stylesheet route to protect.

When no callback is registered, the gate falls back to "allow only in `local`."

## Path and middleware

Both are configurable:

```php
// config/trail.php
'path'       => env('TRAIL_PATH', 'trail'), // URL prefix
'middleware' => ['web'],                     // applied before the auth gate
```

Change `path` to mount the dashboard somewhere else; the API routes follow it (`/<path>/api/*`). The `Authorize` gate is always appended to your middleware stack.

The API is fully documented in [[JSON API Reference]]. The design tokens and components are in [[Theming & Design System]].
