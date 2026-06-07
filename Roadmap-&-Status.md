What's shipped, and what's next. No dates.

## Shipped

- ✅ `Trail::track()` with the `sync` and `queue` recorders
- ✅ The fluent builder — `for()`, `anonymous()`, `withSession()`, `withContext()`, `sync()`/`queue()`
- ✅ Polymorphic actor + the `HasTrail` trait (`trailEvents()`, `track()`)
- ✅ Configurable actor resolver, `morphMap`-aware
- ✅ Auto-registered routes under `/trail`
- ✅ JSON API — `GET /api/events`, `/api/metrics` (totals, unique subjects, top events, time series), `/api/funnel` (rate, drop-off, overall conversion)
- ✅ Dashboard auth gate (`Trail::auth(...)`, local-only by default, 403 when denied)
- ✅ Custom recorders via `RecorderManager::extend()`
- ✅ The design system — `--trail-*` token layer, Tailwind v4 `@theme` bridge, navigable showcase at `/trail`, CSS served at `/trail/trail.css`, publishable via `--tag=trail-styles`

## Coming soon

- ⏳ The `ingest` recorder — in-memory / Redis buffer with batched flush (3rd recording mode)
- ⏳ Pre-computed aggregates and the `trail:aggregate`, `trail:prune`, `trail:install` commands
- ⏳ Automatic request-context capture and opt-in page-view tracking
- ⏳ The visual dashboard screens — Overview, Events explorer, Funnels, Subject timeline (the JSON API that feeds them is already live)
- ⏳ Pluggable storage drivers (e.g. ClickHouse) for very high volume

Anything marked **Coming soon** elsewhere in this wiki maps to this list. The frozen JSON API contract means new fields land additively — nothing already published gets renamed or removed.
