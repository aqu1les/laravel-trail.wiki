What's shipped, and what's next. No dates.

## Shipped

- ✅ `Trail::track()` with the `sync`, `queue` and `ingest` recorders
- ✅ The fluent builder - `for()`, `anonymous()`, `withSession()`, `withContext()`, `sync()`/`queue()`/`ingest()`
- ✅ Polymorphic actor + the `HasTrail` trait (`trailEvents()`, `track()`)
- ✅ Configurable actor resolver, `morphMap`-aware
- ✅ Fluent read helpers - `Trail::events()`, `Trail::count()`, `Trail::funnel()`
- ✅ `ingest` recorder - pluggable buffer (`redis` across requests, or `memory`) with batched flush
- ✅ Pre-computed aggregates + the `trail:aggregate`, `trail:prune`, `trail:install` commands
- ✅ Automatic request-context capture (privacy-aware) and opt-in page-view tracking
- ✅ Auto-registered routes under `/trail`
- ✅ JSON API - `GET /api/events`, `/api/metrics` (totals, unique subjects, top events, time series), `/api/funnel` (rate, drop-off, overall conversion)
- ✅ Dashboard auth gate (`Trail::auth(...)`, local-only by default, 403 when denied)
- ✅ Custom recorders via `RecorderManager::extend()`
- ✅ The design system - `--trail-*` token layer, Tailwind v4 `@theme` bridge, navigable showcase at `/trail`, pre-compiled CSS shipped inline (Pulse pattern, zero config), publishable via `--tag=trail-styles`

## Coming soon

- ⏳ The visual dashboard screens - Overview, Events explorer, Funnels, Subject timeline (the read helpers and JSON API that feed them are already live)
- ⏳ Pluggable storage drivers (e.g. ClickHouse) for very high volume

Anything marked **Coming soon** elsewhere in this wiki maps to this list. The frozen JSON API contract means new fields land additively - nothing already published gets renamed or removed.
