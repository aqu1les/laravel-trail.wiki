Point an external MCP client (Claude Desktop, Cursor, Claude Code) at your app and analyze your own
behavioral data through an LLM: "why did conversion drop last week", "what do users do right before
they churn", "summarize yesterday's activity". The Dashboard MCP exposes the same read data as the
dashboard and the JSON API, as a small set of curated, **read-only** tools plus an analysis prompt.

It is off by default and built on the official [`laravel/mcp`](https://github.com/laravel/mcp)
package, which stays an optional dependency. Consumers who do not use it never pull it in.

## Who it is for

The Dashboard MCP is the **owner-facing** surface. A human operator connects an MCP client from their
own machine to a deployment and holds a token. This is a different principal from the app itself
(the JSON API and the browser ingest endpoint run in-band under the `web` group, session and CSRF).
Because the principals, transport, and auth all differ, the Dashboard MCP has its own route, its own
stateless pipeline, and its own gate. It does not reuse the dashboard/API group or gate.

## How it works

```
External MCP client (Claude Desktop / Cursor / Claude Code)
  -> HTTP streamable transport
  -> POST /mcp/trail                 (stateless: no web group, session, or CSRF)
       + Authorize:mcp gate          (Trail::canAccessMcp, default deny in production)
  -> Dashboard MCP server
       tools:  trail_catalog, trail_metrics, trail_funnel, trail_events
       prompt: trail_analysis
  -> reads the same query layer the dashboard uses
  -> structured response + provenance footer (source / freshness / truncation)
```

## Install

The protocol layer needs the optional package:

```bash
composer require laravel/mcp
```

If you enable the feature without installing the package, Trail logs a clear warning once and boots
normally - nothing MCP loads.

## Enable it

Turn it on and set a token in your environment:

```env
TRAIL_MCP_DASHBOARD=true
TRAIL_MCP_DASHBOARD_TOKEN=your-long-random-token
```

The server mounts at `/mcp/trail` by default. Change the path with `TRAIL_MCP_DASHBOARD_PATH`.

## The gate

The Dashboard MCP has its own gate, independent of the dashboard (`Trail::auth`) and the browser
ingest gate (`Trail::ingestUsing`). The default is **stricter** than the dashboard: it denies
everything outside the `local` environment, because this is an outward-facing read firehose. In
production it stays closed until you register a check.

Token-first is the recommended setup. Validate the bearer token the operator pastes into their MCP
client, typically from a service provider:

```php
use Trail\Trail\Trail;

Trail::mcpUsing(fn ($request) => hash_equals(
    config('trail.mcp.dashboard.token', ''),
    (string) $request->bearerToken(),
));
```

The gate receives the `Illuminate\Http\Request`, so you can layer anything you like on top -
`laravel/mcp`'s native OAuth2 / Sanctum support, IP allowlists, per-user scoping. If the gate says
no, the request gets a 403, the same as the dashboard.

| Gate | Method | Default | Protects |
| --- | --- | --- | --- |
| Dashboard / read API | `Trail::auth(...)` | local-only | `/trail` screens + `GET /api/*` |
| Browser ingest | `Trail::ingestUsing(...)` | allow (anonymous) | `POST /api/ingest` |
| Dashboard MCP | `Trail::mcpUsing(...)` | **deny in production**, allow local | `POST /mcp/trail` |

## Connect a client

Point your MCP client at the streamable HTTP endpoint and send the token in the `Authorization`
header:

```
URL:    https://your-app.com/mcp/trail
Header: Authorization: Bearer your-long-random-token
```

For Claude Code, add it from the terminal with one command:

```bash
claude mcp add --transport http trail https://your-app.com/mcp/trail \
  --header "Authorization: Bearer your-long-random-token"
```

Locally, point it at your dev server instead (the gate already allows `local`):

```bash
claude mcp add --transport http trail http://localhost:8000/mcp/trail \
  --header "Authorization: Bearer your-long-random-token"
```

Confirm it connected with `claude mcp list`.

Once connected, load the `trail_analysis` prompt first - it tells the model how to use the tools -
then ask your questions in natural language.

## The tools

All four are read-only and carry a provenance footer (see below). Token-efficient, short field names.

### `trail_catalog` - discovery, call first

Arguments: `from?`, `to?` (optional ISO-8601 window).

Returns, per event name: `count`, a `value` summary (`sum`, `min`, `max`) when the event carries a
numeric value (otherwise `null`), `first_seen`, `last_seen`, `unique_subjects`, and the distinct
`subject_types` seen. Use it to learn the app's actual event vocabulary before querying anything.

### `trail_metrics` - aggregate overview

Arguments: `from`, `to` (required), `period` (`hour` | `day` | `week` | `month`, default `day`),
`name?`, `limit?` (default 10).

Returns `total_events`, `unique_subjects`, `top_events`, and a per-bucket time series. Reads from the
pre-computed `trail_aggregates` table when the requested period and range are covered by rolled-up
data, and falls back to live events otherwise. The provenance footer reports which source was used.
When served from aggregates, `unique_subjects` comes back `null` (it cannot be derived exactly from
rollups) with a note - query a bounded range to get the exact count from events.

### `trail_funnel` - conversion

Arguments: `steps[]` (ordered event names, required), `from?`, `to?`.

Returns per-step `count`, `rate`, `drop_off`, and the `overall_conversion`. Membership-based: each
step counts the subjects who completed it and every preceding step.

### `trail_events` - bounded drill-down

Arguments: `name?`, `subject_type?`, `subject_id?`, `session_id?`, `from?`, `to?`,
`order?` (`asc` | `desc`, default `desc`), `limit?` (default 50, hard cap 200),
`include_properties?` (default `false`).

Returns per event: `name`, `value`, `occurred_at`, `subject_type`, `subject_id`, `session_id`. Use it
only to investigate specific sessions or subjects, not to total things up - prefer `trail_metrics`
for that. Over-cap requests are clamped and the response is marked `truncated`.

`properties` and `context` are **omitted by default** (privacy-first). `include_properties` only
takes effect when the global switch `trail.mcp.dashboard.expose_properties` is `true`; otherwise the
argument is ignored and the response notes that property exposure is disabled by config.

### `trail_analysis` - the prompt

A prompt that encodes how to analyze, not just the tools: start with `trail_catalog`; prefer the
aggregate tools for trends and totals; use `trail_events` only for specific sessions or subjects;
remember `value` serializes as a string; treat any `truncated` result as a sample, not a total; cite
the provenance footer when stating freshness.

## Provenance footer

Every tool response carries a small footer so the model (and you) can judge trust:

- `source` - `aggregates` or `events`.
- `as_of` / `last_aggregated_at` - freshness of the underlying data.
- `truncated` - `true` when a cap was applied, with the applied `limit`.

## A note on `value`

As in the JSON API, `value` serializes as a **string** (it is a `decimal:4` cast). Coerce it to a
number before doing math - the analysis prompt reminds the model of this.

## Configuration

The full block in `config/trail.php`:

```php
'mcp' => [
    'dashboard' => [
        'enabled'           => env('TRAIL_MCP_DASHBOARD', false),
        'path'              => env('TRAIL_MCP_DASHBOARD_PATH', 'mcp/trail'),
        'middleware'        => [],          // stateless; add throttle/etc. as needed
        'token'             => env('TRAIL_MCP_DASHBOARD_TOKEN'),
        'expose_properties' => false,       // master switch for include_properties
        'events_max'        => 200,         // hard cap for trail_events.limit
    ],
],
```

Add rate limiting or any other middleware to the stateless pipeline via `mcp.dashboard.middleware`.

See [[Configuration]] for the rest of the config, [[JSON API Reference]] for the same data over HTTP,
and [[Privacy]] for how event content is handled.
