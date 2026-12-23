# Agent Guide

## Scope
Standalone static frontend served by nginx. The backend lives in another repository.
Do not add server code, a database, or backend business logic here.

## Stack
- Static HTML, plain CSS with custom properties, small vanilla JS
- htmx 4.0.2, self-hosted. Not htmx 2: do not copy htmx 2 syntax
- nginx: static files, SSI for shared header and footer, reverse proxy to the backend
- No React, Vue, Angular, jQuery, bundler, or client-side state store

For any page, htmx, or nginx work, load the `htmx` skill which is located in `.junie/skills/htmx/SKILL.md`.

## Layout
- `public/`: pages (`index.html`, `products.html`, `product.html`, `cart.html`, `checkout.html`)
- `public/partials/`: header, footer, head tags
- `public/{css,js,vendor,img}/`
- `nginx/default.conf.template`
- `mocks/fragments/`: sample backend responses for offline work
- `docs/api-contract.md`: every fragment endpoint this frontend calls

## Backend contract
- The browser calls only relative URLs under `/fragments/`. nginx proxies them.
- Responses are HTML fragments, not JSON.
- Before using a new endpoint, record method, URL, parameters, status codes and sample HTML in `docs/api-contract.md`.
- If an endpoint is missing, add a mock, mark it `PROPOSED`, and tell the user. Never invent it silently.

## Rules
- The backend owns prices, stock, discounts and totals. Never calculate them in JS.
- No secrets or API keys in this repo: everything here is public.
- No inline `<script>`, `hx-on`, or `js:` values, so a strict CSP stays possible.
- Semantic HTML, labelled inputs, keyboard access, `aria-live="polite"` for messages.
- Mobile first: check at 360px width.
- Every dynamic area has loading, empty and error states.
- Card data goes only to the payment provider's hosted fields or page.

## Definition of done
- Pages work on direct load, reload and back button.
- Browse, search, add to cart and checkout work with no console errors.
- `nginx -t` passes in the container.
- The API contract matches the code.
- No new dependency without asking first.

## Themes
This ecommerce website is using a soft pastel theme, load the `theme` skill which is located in `.junie/skills/theme/SKILL.md`.