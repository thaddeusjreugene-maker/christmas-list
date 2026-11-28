# Christmas List

A shared Christmas shopping list for Thad and Madison. One page (`index.html`), no build step.

- Gifts are grouped by person, with budget, price paid, status (Idea → Ordered → Bought → Wrapped), where to buy, and notes.
- Tap a status pill to move it forward. Tap a gift to edit or delete it.
- Changes sync between devices every 15 seconds and whenever the page is reopened.
- Protected by one shared passcode, set the first time the site is opened. Ten wrong tries locks it for 15 minutes.

## Data

Stored in the Ridgeline Supabase project in two tables, `xmas_gifts` and `xmas_cfg`. Nobody can read them directly; the page only reaches them through the `xmas_*` database functions, which check the passcode.

## Hosting

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.

## Add to Home Screen

On iPhone, open the site in Safari → Share → Add to Home Screen.
