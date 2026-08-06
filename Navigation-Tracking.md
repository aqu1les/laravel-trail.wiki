Trail's automatic page tracking (`auto_track.page_views`) records one `page.viewed` event per
Navigation. This page explains exactly what qualifies, what is deliberately excluded, and how to
change the rule.

## What counts as a Navigation

A Navigation is the document load or Inertia visit that changes the page the actor is looking at.
Everything else the browser fetches on the actor's behalf is not a Navigation, even when it is a
`GET` and even when it returns a full page of markup.

## The rule

The rule is entirely request-side; it never inspects the response. Evaluated in order, the first
row that matches decides:

| Order | Signal | Verdict |
| --- | --- | --- |
| 1 | Not a `GET` request | Not a Navigation |
| 2 | `X-Inertia` present, and none of `X-Inertia-Partial-Data`, `X-Inertia-Partial-Except`, `X-Inertia-Partial-Component`, `Cache-Control: no-cache`, or `Purpose: prefetch` | Navigation |
| 3 | `X-Livewire-Navigate` present | Navigation |
| 4 | `Sec-Fetch-Dest: document` | Navigation |
| 5 | `Sec-Fetch-Dest` absent, and `Accept` contains `text/html` | Navigation |
| 6 | None of the above | Not a Navigation |

Order matters and is not incidental. A real Inertia visit and a real Livewire visit are both XHR
underneath, so both carry `Sec-Fetch-Dest: empty` - if the `Sec-Fetch-Dest` check ran first it
would reject every one of them. The Inertia and Livewire markers are checked before it. The
`Accept` fallback exists for pre-2023 browsers and any context where the browser omits Fetch
Metadata entirely, while still rejecting `fetch()`, which defaults to `Accept: */*`.

## What's deliberately excluded

- **Partial reload.** An Inertia request that refreshes some props of the page the actor is
  already on, including deferred props and infinite scroll. Marked by `X-Inertia-Partial-Data`,
  `X-Inertia-Partial-Except` or `X-Inertia-Partial-Component`.
- **`router.poll()`.** A request issued on a timer to refresh the current page - the actor did not
  go anywhere. `router.poll()` is implemented on top of `router.reload()`, which sets
  `Cache-Control: no-cache`, so both are excluded by that header.
- **Prefetch.** A request speculatively issued for a page the actor might visit next, and may
  never be visited at all. Inertia marks it with `Purpose: prefetch`.
- **Background fetch.** Any `fetch`/`XHR` an already-loaded page makes for data - API calls,
  autocomplete, lazy dropdowns, downloads. These carry `Sec-Fetch-Dest: empty` or no Fetch
  Metadata with a non-HTML `Accept`, so they fall through every row of the table.

## Overriding the rule

Register a closure from your service provider to replace the default rule entirely:

```php
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;
use Trail\Trail\Facades\Trail;

// In AppServiceProvider::boot()
Trail::trackPageViewsUsing(
    fn (Request $request, Response $response) => $response->getStatusCode() < 300
        && $request->isMethod('GET'),
);
```

The closure receives both the request and the response, so you can filter by status even though
the default rule does not.

`auto_track.ignore` still applies on top of the closure, even though the closure replaces
everything else the default rule does. It is the one invariant the package holds over itself:
`trail*` is what stops the dashboard from recording its own page views and measuring the act of
looking at the measurements. The most obvious way to restore the old "any GET" behaviour is to
copy `fn ($request) => $request->isMethod('GET')` out of these docs, and if that also cleared
`ignore` it would silently enable the dashboard observing itself. Anyone who genuinely wants to
track the dashboard can empty `ignore` in config as well.

## Known limitations

- **`wire:navigate.hover` prefetch counts as a Navigation.** Livewire's hover prefetch goes
  through the same function as a real navigation, with identical headers, so there is no header to
  filter on. This is contained by the fact that prefetch is opt-in per link - plain
  `wire:navigate` does not prefetch. The closure above is the escape hatch if you need to exclude
  it anyway.
- **Redirects count twice.** A `GET /dashboard` answering `302` to `/login` is itself a top-level
  navigation with `Sec-Fetch-Dest: document`, and so is the destination it redirects to. Filtering
  this out would require reading the response status, which the default rule deliberately does
  not do. The closure above, which receives the `Response`, is the fix for apps that care.
- **A client that sends neither `Sec-Fetch-*` nor `Accept: text/html` is not counted.** This drops
  most bots and scanners, which is desirable, and would also drop an exotic non-browser client.
- **A prerendered page's real Navigation goes uncounted.** Browser-level prerender (Chrome
  speculation rules) sends `Sec-Fetch-Dest: document` with `Sec-Purpose: prefetch;prerender`, which
  is excluded so the speculative load itself is not recorded. If the actor then does navigate to
  that page, the browser serves it from the prerender cache without a second request, so the
  genuine Navigation is never seen by the server and is not counted either. This is accepted: the
  alternative is counting every speculative prefetch as a Navigation, which is worse.

## Page views: pick one source

If you enable the server-side `page_views` auto-capture (see [[Configuration]]), do not also turn
on the client's `autoPageViews` - Inertia visits are real Laravel requests and already pass
through the `TrackPageView` middleware, so enabling both double-counts. Pick server-side or
client-side, not both.

The client-side `autoPageViews` does not yet apply this rule: it still counts `router.poll()` and
partial reloads, since it listens for Inertia's `navigate` event, which currently fires on those
too. Keep that in mind if you choose the client-side source.
