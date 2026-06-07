Privacy is deliberate in Trail, not an afterthought. The defaults are conservative; you opt *in* to storing more, never out.

## What Trail stores

Trail records event **metadata** — the event name, the properties you choose to pass, the actor, timestamps. It never stores message bodies or page content. Whatever lands in `properties` is whatever *you* put there, so keep PII out of it.

Each event row holds: `name`, `subject_type`/`subject_id`, `session_id`, `properties`, `context`, `value`, `occurred_at`. Nothing else is captured implicitly.

## IP addresses

```php
// config/trail.php
'privacy' => [
    'anonymize_ip'     => true,   // mask before storing
    'store_ip'         => false,  // don't store at all
    'store_user_agent' => true,
],
```

- **Not stored by default.** `store_ip` is `false`, so no IP is written unless you opt in.
- **Anonymized when stored.** With `anonymize_ip` on (the default), the last octet of an IPv4 address is zeroed (`203.0.113.42` → `203.0.113.0`) and an IPv6 address is truncated to its first three blocks (`::`). The full address never touches your database.
- **User agent** is stored by default; turn `store_user_agent` off if you don't want it.

## Retention

```php
'retention' => [
    'events_days'     => env('TRAIL_RETENTION_DAYS', 90),
    'aggregates_days' => 730,
],
```

How long raw events and aggregates are meant to live. The automatic pruning that enforces these windows is **Coming soon** — today these values declare intent but nothing deletes data on its own. See [[Roadmap & Status]].

## Your responsibility

Trail gives you the knobs; you decide what's appropriate for your jurisdiction and users. The one rule it can't enforce for you: don't pass personal data into `properties` or `context` that you wouldn't want sitting in your own database.
