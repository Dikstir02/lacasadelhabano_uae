# La Casa del Habano UAE — Website

Static site for La Casa del Habano UAE, deployed via GitHub Pages.

## Stack
- Pure HTML/CSS/JS (no build step)
- GitHub Pages hosting
- Admin panel at `/admin/` (client-side, password-gated)
- ImageKit for media hosting

## Structure
- `index.html` — main site
- `styles.css` — all styling
- `script.js` — site logic (carousels, news, WhatsApp, auth, reserve flow)
- `audio.js` — background music
- `js/events-data.js` — `window.LCDH_EVENTS` (source of truth for events)
- `js/news-data.js` — `window.LCDH_NEWS` (source of truth for news)
- `js/site-settings.js` — `window.LCDH_SETTINGS` (accounts, settings)
- `js/reserve-logs.js` — `window.LCDH_RESERVE_LOGS` (auto-pushed reserve logs)
- `admin/` — admin CMS (events, news, accounts, reserve logs, GitHub sync)
- `verify/` — reserve code verification page

## Sections
- Hero, Heritage, Experience, Locations, About, News, Events
- News: Global/Local tabs, sorted by date, product-release auth flow
- Events carousel with swipe
- Brands marquee
- WhatsApp chat widget (footer)
- Audio toggle

## Admin
- Open `/admin/`, login. Tabs: Events, News, Members, Reserve Logs.
- GitHub Sync: pull/push data files via PAT.
- News publish: single "SAVE ALL CHANGES" button pushes all news.
- Reserve logs: customers auto-push to GitHub; admin pulls.

## Reserve flow
- Product release news → RESERVE NOW → auth modal → WhatsApp message with ref code → saved to localStorage + GitHub.
- Verify page `/verify/` validates ref codes.

## Local dev
`python -m http.server 3000` → http://localhost:3000