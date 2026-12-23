---
name: pastel-theme
description: Use when styling or restyling any page, component, or htmx fragment of the ecommerce storefront. Defines the pastel colors, type, spacing and component styles.
---

# Pastel storefront theme

## Tokens
Put these in `public/css/theme.css`. Components use the variables, never raw hex values.

```css
:root {
  color-scheme: light;
 
  --bg: #FBFAFD;
  --surface: #FFFFFF;
  --ink: #2E2A3B;
  --ink-muted: #5F5A70;
  --line: #E6E1F0;
  --line-strong: #857F99;
 
  --lilac: #CDBDF2;
  --lilac-hover: #BBA6EC;
  --mint: #C3E8D7;
  --peach: #FFD6C4;
  --butter: #FFEBAE;
  --sky: #CBE4F6;
  --rose: #FFDDE3;
 
  --link: #5B3FA8;
  --danger: #9C2A42;
 
  --radius-control: 8px;
  --radius-card: 14px;
  --space-1: .25rem;
  --space-2: .5rem;
  --space-3: 1rem;
  --space-4: 1.5rem;
  --space-5: 2.5rem;
 
  --font: ui-rounded, "SF Pro Rounded", Nunito, system-ui, sans-serif;
}
```

## Color roles
| Color | Use |
|---|---|
| lilac | primary button, active menu item |
| mint | in stock, success messages |
| butter | low stock, warnings |
| peach | sale and promo badges |
| sky | information, product image background |
| rose | error background, with `--danger` text |

- Pastels are backgrounds. Text on them is always `--ink` (or `--danger` on rose).
- Never use white text on a pastel, or pastel text on white.
- Most of the page stays `--bg` and `--surface`. Product photos should be the most colorful thing.

## Base
```css
body { background: var(--bg); color: var(--ink); font: 1rem/1.6 var(--font); margin: 0; }
a { color: var(--link); }
:focus-visible { outline: 3px solid var(--link); outline-offset: 2px; }
 
.btn {
  background: var(--lilac); color: var(--ink);
  border: 0; border-radius: var(--radius-control);
  padding: .7rem 1.2rem; font: inherit; font-weight: 700;
  min-height: 44px; cursor: pointer;
}
.btn:hover { background: var(--lilac-hover); }
.btn:disabled { opacity: .55; cursor: wait; }
.btn-secondary { background: var(--surface); border: 1px solid var(--line-strong); }
 
input, select, textarea {
  border: 1px solid var(--line-strong); border-radius: var(--radius-control);
  padding: .6rem .75rem; font: inherit; background: var(--surface); color: var(--ink);
}
 
.product-grid {
  display: grid; gap: var(--space-4);
  grid-template-columns: repeat(auto-fill, minmax(min(15rem, 100%), 1fr));
}
.product-card {
  background: var(--surface); border: 1px solid var(--line);
  border-radius: var(--radius-card); padding: var(--space-3);
}
.product-card img {
  width: 100%; aspect-ratio: 4 / 5; object-fit: cover;
  background: var(--sky); border-radius: var(--radius-control);
}
 
.badge { border-radius: 999px; padding: .15rem .6rem; font-size: .85rem; font-weight: 700; }
.badge-sale { background: var(--peach); }
.badge-stock { background: var(--mint); }
.badge-low { background: var(--butter); }
.error { background: var(--rose); color: var(--danger); padding: var(--space-3); }
 
.htmx-indicator { display: none; }
.htmx-request .htmx-indicator, .htmx-request.htmx-indicator { display: inline; }
```

## Rules
- Link `theme.css` from the head partial so every page gets it.
- No inline `style` attributes: the CSP blocks them.
- No external fonts or CSS. To use Nunito, self-host it in `public/fonts/`.
- No gradients or heavy shadows.
- Keep htmx attributes and element IDs unchanged while restyling.
- Check each page at 360px and by keyboard.
 