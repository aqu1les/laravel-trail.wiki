All three endpoints live under `config('trail.path')` (default `trail`), behind the dashboard auth gate (see [[The Dashboard]]). Everything is JSON. Dates are ISO-8601. `value` is a decimal and serializes as a **string** (e.g. `"97.0000"`) - call `parseFloat` on it in the client.

Legend: ✅ shipped today · 🆕 part of the frozen contract, not yet returned by the backend (the UI mocks it until then).

## `GET /api/events` ✅

The events explorer - and the timeline for a single actor (just filter by `subject_*`). Returns a standard Laravel paginator, newest first.

**Query params:** `name`, `subject_type`, `subject_id`, `session_id`, `from`, `to`, `per_page` (default 50), `page`, `order` (`asc|desc`, default `desc`).

```json
{
  "data": [
    {
      "id": 42,
      "uuid": "9b2c...",
      "name": "order.placed",
      "subject_type": "App\\Models\\User",
      "subject_id": 5,
      "session_id": null,
      "properties": { "order_id": 7 },
      "context": { "referrer": "newsletter" },
      "value": "97.0000",
      "occurred_at": "2026-06-07T12:00:00+00:00",
      "created_at": "2026-06-07T12:00:00+00:00"
    }
  ],
  "links": { "first": "...", "last": "...", "prev": null, "next": "..." },
  "meta": { "current_page": 1, "from": 1, "last_page": 3, "per_page": 50, "to": 50, "total": 120 }
}
```

## `GET /api/metrics` ✅

Feeds the Overview screen.

**Query params:** `from`, `to`, `period` (`hour|day|week|month`, default `day`), `limit` (top events, default 10).

```json
{
  "range": { "from": "2026-05-08T00:00:00+00:00", "to": "2026-06-07T23:59:59+00:00", "period": "day" },
  "total_events": 1234,
  "unique_subjects": 87,
  "top_events": [ { "name": "order.placed", "count": 210 } ],
  "series": [ { "bucket": "2026-06-06", "count": 42, "unique_subjects": 18 } ]
}
```

- ✅ `total_events`, `unique_subjects`, `top_events`, `range` (echo of the resolved params), `series` (time series bucketed by `period`).
- `series` buckets are formatted by period: `Y-m-d H:00` (hour), `Y-m-d` (day), `o-\WW` (week), `Y-m` (month).

## `GET /api/funnel` ✅

The funnels screen. Pass an ordered list of event names; each step counts the subjects who completed it and every preceding step.

**Query params:** `steps[]` (event names, in order), `from`, `to`.

```json
{
  "steps": [
    { "name": "signup",    "count": 100, "rate": 1.0,  "drop_off": 0 },
    { "name": "activated", "count": 60,  "rate": 0.6,  "drop_off": 40 },
    { "name": "purchase",  "count": 25,  "rate": 0.25, "drop_off": 35 }
  ],
  "overall_conversion": 0.25
}
```

- ✅ `steps[].name`, `steps[].count`, `steps[].rate` (count ÷ first step), `steps[].drop_off` (previous step − current), `overall_conversion` (last ÷ first).
- Conversion is membership-based: a subject counts toward a step if they performed it *and* every step before it, in any temporal order. Only events with a subject are counted; anonymous events are ignored.

## Errors

The standard Laravel envelope: **403** when the auth gate denies the request, **422** with `{ "message", "errors": {...} }` on invalid validation.

## A note on the contract

The API contract is frozen and changes are additive only - keys already published here are never renamed, removed, or retyped. New keys may appear. Build against it with confidence.
