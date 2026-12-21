# Last Place Wheel — fantasy football punishment wheel (slug `punish`)

A static site with no build step, hosted on GitHub Pages at
https://oferaltman11-spec.github.io/fantasy-punishment-wheel/ (all links are relative, so it also works at a domain root).

**Free:** a wheel of 12 classic last-place punishments, or your own list (add, paste or share it via a `#w=` link). The spin is fair (equal slices, `crypto.getRandomValues`). You can enter the loser's name and share the result.
**League Pass ($4.99 USD, one-time, lifetime):**
- 158-punishment library with Mild/Medium/Savage tiers, filters (category, cost, effort, public/private, remote) and a one-tap 12-slice wheel builder
- League name, colors and season on everything
- Commissioner Mode: full screen, WebAudio drumroll, an 11 s slow-down that ends near a slice edge, crash plus sad trombone, confetti
- Certificate of Shame: canvas to PNG, with print and share
- Group-chat result card (1080x1350 PNG)
- Punishment draft: pass the phone around; each manager's pick stays hidden until it is spun

## Config (top of the main `<script>` in index.html AND pricing/index.html)
```js
const SITE = 'punish';
const API = 'https://wheel-access.riggewheel.workers.dev';
const LINKS = { lifetime: 'TODO_STRIPE_LIFETIME' };
```
Replace `TODO_STRIPE_LIFETIME` in both files with the Stripe Payment Link for League Pass. Until then, the buy buttons show a "Checkout opens soon" toast.
Set the Payment Link's success URL to:
`https://oferaltman11-spec.github.io/fantasy-punishment-wheel/?session_id={CHECKOUT_SESSION_ID}`
Add the League Pass `prod_` ID to `SITES.punish.products` in the Worker.

Unlock flow (model A verify, one plan):
- After paying, the visitor returns with `?session_id=`. The page calls `POST /verify` and stores `localStorage.punish_access = {email, checked}`.
- Returning visitors use the "Already bought?" email form, either in the unlock modal or at `/?unlock=1`.
- The stored email is re-checked once every 24 h. If the server says it is inactive (for example if a payment is reversed), the features lock again.
- For local testing, add `?mockpay=1` to treat the visitor as paid.

## Files
- `index.html`: the tool. It is GENERATED from `_qa/index.src.html` together with `_qa/library.txt`.
- `ideas/`, `pricing/`, `privacy/`, `terms/` and `404.html`: also generated (`_qa/build.py`, `_qa/pages.py`, `_qa/page.tpl.html`).
- To change content, edit the files in `_qa/` and run `python3 _qa/build.py`. `_qa/` is git-ignored and must stay out of the repo, so keep a copy of it somewhere else, or decide to edit the built HTML by hand from now on.
- Base URL for canonical/og/sitemap/JSON-LD: `https://oferaltman11-spec.github.io/fantasy-punishment-wheel`. Search-replace it when a domain is bought.
- Images: `icon.png`, `apple-touch-icon.png`, `favicon-32.png` and `og.png` are made with `_qa/make_images.py`.

## Deploy
Push the folder contents (minus `_qa/`) to the repo root and enable Pages from the main branch. There is no CNAME yet.
