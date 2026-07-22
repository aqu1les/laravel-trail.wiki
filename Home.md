Trail is event tracking for Laravel that lives **inside your app**. One line records an event. Events are tied to whoever - or whatever - did them: a user, a team, an anonymous visitor. They're stored in your own database, on your own terms. No third-party pixel, no data leaving your servers, no upsell to see last week's numbers.

```php
Trail::track('order.placed', ['order_id' => $order->id], value: $order->total);
```

That's the whole API surface you need to get started. Everything else is sugar.

## Why you'd use it

The data you'd want to answer "who churned, and what did they do right before" already lives in your database - it's just never written down. Trail writes it down, in a shape you query with plain Eloquent, and keeps the actor polymorphic so it works whether your "user" is a `User`, a `Team`, or a `Customer`.

- **Convention over configuration.** Works out of the box with `App\Models\User`. Everything is overridable.
- **Polymorphic by design.** Track any model, not just users.
- **Your database, your rules.** Uses your default connection. Point it elsewhere if you want.
- **Privacy first.** IPs are anonymized by default and event *content* is never stored - only metadata.

## Documentation

**Getting started**
- [[Installation]] - Composer, migrations, requirements.
- [[Quick Start]] - three steps from install to reading events back.
- [[Going to Production]] - the checklist: worker, auth gate, scheduling.

**Usage**
- [[Tracking Events]] - the full fluent `track` API and read helpers.
- [[Polymorphic Actors]] - the `HasTrail` trait and the actor resolver.
- [[Recording Modes]] - sync, queue, ingest, and custom recorders.
- [[Commands & Scheduling]] - `trail:aggregate`, `trail:prune`, `trail:install`.

**Dashboard**
- [[The Dashboard]] - the routes Trail registers under `/trail`.
- [[Paths]] - the real ordered journeys actors took after a start event.
- [[JSON API Reference]] - `events`, `metrics`, `funnel`.
- [[Theming & Design System]] - the `--trail-*` token layer and Tailwind v4 bridge.

**Reference**
- [[Configuration]] - every option in `config/trail.php`.
- [[Privacy]] - what Trail stores and what it doesn't.
- [[Roadmap & Status]] - shipped vs. coming.

## Requirements

- PHP 8.3+
- Laravel 11, 12 or 13
