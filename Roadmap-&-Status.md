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
- ✅ The design system - `--trail-*` token layer, Tailwind v4 `@theme` bridge, navigable showcase at `/trail/design-system`, pre-compiled CSS shipped inline (Pulse pattern, zero config), publishable via `--tag=trail-styles`
- ✅ Visual dashboard screens - Overview (`/trail`), Events explorer (`/trail/events`) and Subject timeline (`/trail/timeline`), server-rendered with Blade + Livewire, with every filter reflected in the URL. See [[The Dashboard]]
- ✅ Paths screen (`/trail/paths`) - reconstructs the real ordered journeys actors took after a start event, with an optional end event to narrow to completed paths. See [[Paths]]
- ✅ Browser / SPA event capture - `POST /api/ingest` batch endpoint, publishable TypeScript client (`--tag=trail-js`), separate view/write gates (`Trail::ingestUsing`), `Trail::routes()` + `register_routes` for route customization. See [[Browser Tracking]]
- ✅ Dashboard MCP - owner-facing, read-only MCP server (`trail_catalog`, `trail_metrics`, `trail_funnel`, `trail_events` + `trail_analysis` prompt) on a stateless `/mcp/trail` route with its own token gate (`Trail::mcpUsing`). Optional `laravel/mcp` dependency, off by default. See [[Dashboard MCP]]

## Coming soon

- ⏳ The Funnels dashboard screen (the funnel JSON API and the `trail_funnel` MCP tool are already live; only the visual screen is pending)
- ⏳ Tree mode on the Paths screen - the aggregate branch view, grouping the same reconstructed paths by prefix instead of listing one row per actor
- ⏳ A published npm package for the browser client (`@trail/vue`)
- ⏳ Decoupled / cross-origin capture (public write key + CORS) and client-side `identify()`
- ⏳ Pluggable storage drivers (e.g. ClickHouse) for very high volume

Anything marked **Coming soon** elsewhere in this wiki maps to this list. The frozen JSON API contract means new fields land additively - nothing already published gets renamed or removed.
