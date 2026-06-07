Three steps: mark your actor, record an event, read it back.

## 1. Add the trait to your actor

Whatever you consider the "actor" — usually your `User` — gets the `HasTrail` trait:

```php
use Trail\Trail\Concerns\HasTrail;

class User extends Authenticatable
{
    use HasTrail;
}
```

The trait adds a `trailEvents()` relation and a `track()` shortcut. See [[Polymorphic Actors]] for tracking non-user models.

## 2. Track something

```php
use Trail\Trail\Facades\Trail;

// Attributed to the authenticated user automatically
Trail::track('product.viewed', ['sku' => $product->sku]);

// Or straight from the model
$user->track('profile.updated', ['field' => 'avatar']);
```

When you call `Trail::track()` without naming an actor, Trail resolves one from the configured resolver — `auth()->user()` by default.

Use a `domain.action` naming convention (`order.placed`, `onboarding.step_completed`). It keeps your event list readable and your funnels easy to build.

## 3. Read it back

Through Eloquent:

```php
$user->trailEvents()->latest('occurred_at')->get();
```

Or through the JSON API at `/trail/api/*`:

```bash
curl /trail/api/events
```

See [[Tracking Events]] for the full `track` API, and [[JSON API Reference]] for the endpoints.
