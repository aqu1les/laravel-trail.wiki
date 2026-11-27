The facade reads like a sentence. You start broad and narrow down with fluent methods, then call `track()`.

```php
use Trail\Trail\Facades\Trail;

// Bare event - actor resolved from the configured resolver (auth user by default)
Trail::track('dashboard.opened');

// With properties and a numeric value (revenue, duration, score…)
Trail::track('subscription.created', ['plan' => 'pro'], value: 97.00);

// Attribute to a specific actor - any model works
Trail::for($team)->track('member.invited', ['email' => $email]);

// No actor at all - e.g. a visitor on your landing page
Trail::anonymous()->track('landing.cta_clicked');

// Pin a session or attach extra context
Trail::withSession($sessionId)
    ->withContext(['referrer' => 'newsletter'])
    ->track('signup.started');

// Force how this one event is written, ignoring the global default
Trail::sync()->track('payment.captured');
```

## The methods

| Method | What it does |
| --- | --- |
| `for(Model $subject)` | Attribute the event to a specific actor |
| `anonymous()` | Record with no actor |
| `withSession(string $id)` | Group events under a session id |
| `withContext(array $context)` | Attach arbitrary context (merged, callable multiple times) |
| `withoutContext()` | Skip the automatic request/console context for this call |
| `sync()` / `queue()` / `ingest()` | Override the recording mode for this call (see [[Recording Modes]]) |
| `track(string $name, array $properties = [], ?float $value = null)` | Write the event |

The fluent methods are chainable in any order and each returns a fresh pending event, so `Trail::for($team)->withSession($id)->track(...)` and `Trail::withSession($id)->for($team)->track(...)` are equivalent.

## The `track` signature

```php
track(string $name, array $properties = [], ?float $value = null): ?TrailEvent
```

- **`name`** - the event name. Use `domain.action` in lowercase dot.case: `order.placed`, `onboarding.step_completed`. This convention keeps your event list readable and makes funnels trivial to define.
- **`properties`** - an arbitrary array stored as JSON. Put whatever you want to slice on here. Keep PII out of it (see [[Privacy]]).
- **`value`** - an optional decimal. Use it for revenue, duration, score - anything you'll sum or average. It's stored with 4 decimal places.

`track()` returns the created `TrailEvent` model when written synchronously, or `null` when the write is deferred to a queue. Don't rely on the return value unless you're in `sync()` mode.

## Properties vs. context

Both are free-form JSON arrays, but they answer different questions:

- **`properties`** describe the event - *what happened*. `['sku' => 'ABC', 'qty' => 2]`.
- **`context`** describes the circumstances - *where/how it happened*. `['referrer' => 'newsletter', 'ab_test' => 'b']`.

Use `withContext()` to attach context; it merges, so you can call it more than once.

During a routed HTTP request, Trail fills `context` automatically with the request `url`, `method`
and `referrer` - plus IP and user agent according to your [[Privacy]] settings. When UTM parameters
are present in the query string, `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, and
`utm_content` are captured as additional flat context keys. Only parameters actually present in the
URL are included.

In Artisan commands and queue workers Trail captures process-level context instead: `hostname`, `pid`,
and `command` (the command name, no arguments) by default. `command_arguments` and `server_ip` are
available but opt-in - see `trail.console` in [[Configuration]].

Your `withContext()` values are merged on top and win on conflicts in both cases.

Call `withoutContext()` when the event is about someone other than whoever made the current request, such as a webhook or a visitor's form submission attributed to the page owner. The automatic context is skipped; anything you pass to `withContext()` is still stored.

```php
Trail::for($pageOwner)->withoutContext()->track('lead.captured', ['form' => 'contact']);
```

## Reading events back

Events are plain Eloquent models. Query them through the actor relation:

```php
$user->trailEvents()->where('name', 'order.placed')->latest('occurred_at')->get();
```

Or directly off the model:

```php
use Trail\Trail\Models\TrailEvent;

TrailEvent::query()->where('name', 'order.placed')->sum('value');
```

Each event has: `uuid`, `name`, `subject_type`, `subject_id`, `session_id`, `properties`, `context`, `value`, `occurred_at`, `created_at`. `properties` and `context` are cast to arrays; `value` is cast to `decimal:4`; `occurred_at` and `created_at` are Carbon instances.

### Fluent read helpers

The facade also exposes a small read API - handy in controllers and Livewire components:

```php
Trail::events()->for($user)->between($start, $end)->get();   // Eloquent collection
Trail::events()->for($user)->paginate(25);                   // LengthAwarePaginator
Trail::count('order.placed')->today();                       // int
Trail::funnel(['signup', 'activated', 'purchase']);          // conversion report
```

`Trail::events()` and `Trail::count()` return an `EventQuery` (`for`, `anonymous`, `named`,
`between`, `get`, `paginate`, `count`, `today`, `toBuilder`).
