An event's actor — its *subject* — is polymorphic. It can be any Eloquent model, not just your `User`. Trail stores the actor as a `subject_type` / `subject_id` pair, the same morph columns Laravel uses everywhere else.

## The `HasTrail` trait

Add `HasTrail` to any model you want to attribute events to:

```php
use Trail\Trail\Concerns\HasTrail;

class Team extends Model
{
    use HasTrail;
}
```

It gives the model two things:

```php
$team->trailEvents();                  // MorphMany relation back to its events
$team->track('member.invited', [...]); // shortcut for Trail::for($team)->track(...)
```

`trailEvents()` is a normal relation, so query it however you like:

```php
$team->trailEvents()
    ->where('name', 'member.invited')
    ->latest('occurred_at')
    ->get();
```

## The actor resolver

When you call `Trail::track()` without `for()`, Trail figures out the actor from the resolver in your config. The default is the authenticated user:

```php
// config/trail.php
'subject' => [
    'resolver' => fn () => auth()->user(),
    'model'    => 'App\Models\User',
],
```

Swap the resolver for anything callable — a guard, a tenant, whatever your app considers the current actor:

```php
'subject' => [
    'resolver' => fn () => auth('api')->user(),
    'model'    => App\Models\Customer::class,
],
```

The resolver must return an Eloquent model (or `null`). If it returns `null`, the event is recorded with no actor — the same as calling `anonymous()`.

The `model` key is the model considered "default" for screens that list actors. Override it in your published config to point at your own actor model.

## Naming the actor explicitly

`for()` overrides the resolver for a single call and accepts any model:

```php
Trail::for($team)->track('plan.upgraded', ['plan' => 'enterprise']);
Trail::for($customer)->track('invoice.paid', [], value: $invoice->total);
```

`anonymous()` records with no actor at all — for visitors who aren't logged in:

```php
Trail::anonymous()->track('landing.cta_clicked');
```

## Morph maps

Laravel's `morphMap` is respected. If you've aliased your models, the alias is what lands in `subject_type`, keeping the column clean:

```php
use Illuminate\Database\Eloquent\Relations\Relation;

Relation::morphMap([
    'user' => App\Models\User::class,
    'team' => App\Models\Team::class,
]);
```

After this, a `User` event stores `subject_type = "user"` instead of the full class name.
