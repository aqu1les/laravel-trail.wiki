Trail ships a small design system: a layer of `--trail-*` CSS custom properties (a zinc neutral ramp with a rose accent) plus a Tailwind v4 `@theme` bridge that turns those tokens into utilities. The tokens are the *entire* customization surface — nothing downstream hardcodes a hex value, so overriding a variable retones everything that reads it.

The navigable showcase lives at `/trail`.

## Consuming it in a Tailwind v4 build

Publish the source, then import it after Tailwind:

```bash
php artisan vendor:publish --tag="trail-styles"
```

```css
@import "tailwindcss";
@import "trail/styles.css";
```

`styles.css` is a pure entry point — it only `@import`s the token files, the `@theme` bridge, and the components. That single import brings in everything.

## Without a build

You can also link the stylesheet directly — the dashboard itself does this so it renders on a fresh install with zero `vendor:publish`:

```html
<link rel="stylesheet" href="trail/styles.css">
```

The package even serves a concatenated build at `GET /trail/trail.css` for exactly this reason.

## Overriding tokens

Override any `--trail-*` variable *after* the import. Nothing else has to change:

```css
@import "tailwindcss";
@import "trail/styles.css";

:root {
  --trail-accent:     #6366f1;  /* swap rose for indigo */
  --trail-radius-lg:  16px;      /* rounder cards        */
  --trail-font-sans:  'Geist', system-ui, sans-serif;
}
```

What you can retone this way (full list in the published `tokens/` files):

- **Colors** — `--trail-bg`, `--trail-surface`, `--trail-border`, `--trail-text`, `--trail-accent` (+ `-hover`/`-active`/`-fg`/`-subtle`), semantic `--trail-success`/`-danger`/`-warning`/`-info`, and a six-color chart palette.
- **Typography** — `--trail-font-sans`, `--trail-font-mono`, a px type scale, line heights, tracking, weights.
- **Foundations** — radius, a 4px spacing scale, control/row/sidebar/header sizing, elevation shadows, motion durations and easings.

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

## Where it renders

The `/trail` route renders the design-system showcase — a navigable page that proves the token layer and the `.trail-*` component classes render correctly. Use it as a live reference while theming. The data screens that will be built on top of it are still **Coming soon** (see [[The Dashboard]]).
