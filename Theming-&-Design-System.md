Trail ships a small design system: a layer of `--trail-*` CSS custom properties (a zinc neutral ramp with a rose accent) plus a Tailwind v4 `@theme` bridge that turns those tokens into utilities. The tokens are the *entire* customization surface - nothing downstream hardcodes a hex value, so overriding a variable retones everything that reads it.

The navigable showcase lives at `/trail`.

## Styled out of the box

The dashboard ships its own pre-compiled stylesheet (`dist/trail.css`) and injects it inline, the same way Laravel Pulse does. Install the package and `/trail` is fully styled in every environment, production included - there is nothing to configure. No Tailwind CDN, no `@source` pointing at `vendor/`, no build step on your side.

You only reach for the rest of this page when you want to *rebrand* the dashboard.

## Theming with a Tailwind v4 build

To retone the dashboard you compile your own copy of the stylesheet and point Trail at it. Publish the source, import it after Tailwind, and override any `--trail-*` token *after* the import:

```bash
php artisan vendor:publish --tag="trail-styles"
```

```css
/* resources/css/app.css */
@import "tailwindcss";
@source "../../vendor/aqu1les/laravel-trail/resources/views";  /* the utilities the dashboard uses */
@import "trail/styles.css";                                     /* tokens + components */

:root {
  --trail-accent:     #6366f1;  /* swap rose for indigo */
  --trail-radius-lg:  16px;      /* rounder cards        */
  --trail-font-sans:  'Geist', system-ui, sans-serif;
}
```

`styles.css` is a pure entry point - it only `@import`s the token files, the `@theme` bridge, and the components. Then point Trail at your compiled file:

```php
// config/trail.php  (or TRAIL_DASHBOARD_CSS)
'stylesheet' => '/build/assets/app.css', // e.g. Vite::asset('resources/css/app.css')
```

When `trail.stylesheet` is set, the dashboard loads it instead of the bundled inline stylesheet.

What you can retone this way (full list in the published `tokens/` files):

- **Colors** - `--trail-bg`, `--trail-surface`, `--trail-border`, `--trail-text`, `--trail-accent` (+ `-hover`/`-active`/`-fg`/`-subtle`), semantic `--trail-success`/`-danger`/`-warning`/`-info`, and a six-color chart palette.
- **Typography** - `--trail-font-sans`, `--trail-font-mono`, a px type scale, line heights, tracking, weights.
- **Foundations** - radius, a 4px spacing scale, control/row/sidebar/header sizing, elevation shadows, motion durations and easings.

## The Tailwind utilities

The `@theme` bridge (`tokens/theme.css`) maps the semantic tokens onto Tailwind v4, so you get utilities backed by the same variables:

| Utility | Backed by |
| --- | --- |
| `bg-surface`, `bg-surface-2`, `bg-bg` | `--trail-surface*`, `--trail-bg` |
| `text-content`, `text-muted`, `text-subtle`, `text-faint` | `--trail-text*` |
| `text-accent`, `bg-accent`, `text-accent-fg` | `--trail-accent*` |
| `border-border`, `border-border-strong` | `--trail-border*` |
| `font-sans`, `font-mono` | `--trail-font-*` |
| `rounded-lg`, `rounded-xl`, `shadow-md` … | `--trail-radius-*`, `--trail-shadow-*` |

Because they all resolve through `--trail-*`, your token overrides flow straight into the utilities.

## Dark mode

Dark is the default theme. Light and dark are both defined; the dark palette activates when `.dark` is present on `<html>`:

```html
<html class="dark">
```

`color-scheme` is set per theme, so form controls and scrollbars match.

## Overriding the sidebar footer

The token layer rebrands colors and type; the sidebar footer is the one piece of *markup*
you can replace. By default it renders the authenticated user (initials, name, email), a
theme toggle, and an optional "back to your app" link.

Publish the bundled view and edit it in place:

```bash
php artisan vendor:publish --tag="trail-views"
```

That writes `resources/views/vendor/trail/partials/sidebar-footer.blade.php`, which Trail
renders instead of its own copy. Or leave the bundled view alone and point
`trail.branding.footer_view` at a view of your own:

```php
// config/trail.php
'branding' => [
    'footer_view' => 'admin.trail-footer',
],
```

The back link is driven by config, so for the common case - just adding a way back to your
app - you do not need to publish anything; set `trail.branding.back_url` (or `TRAIL_BACK_URL`)
and `back_label`. See [[Configuration]].

## Where it renders

The `/trail` route renders the design-system showcase - a navigable page that proves the token layer and the `.trail-*` component classes render correctly. Use it as a live reference while theming. The data screens that will be built on top of it are still **Coming soon** (see [[The Dashboard]]).
