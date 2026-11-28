# Christmas List

A shared Christmas shopping list for Thad and Madison. One page (`index.html`), no build step.

- Gifts are grouped by person, with budget, price paid, status (Idea → Ordered → Bought → Wrapped), where to buy, and notes.
- Tap a status pill to move it forward. Tap a gift to edit or delete it.
- Changes sync between devices every 15 seconds and whenever the page is reopened.
- Thad and Madison each have their own passcode. A gift for Thad (Thad, husband…) is hidden from Thad unless he added it himself, and the same for Madison (Madison, Madi, Maddie, wife…). Hidden gifts are left out of totals too. The old shared passcode works only until a person sets their own. Ten wrong tries locks sign-in for 15 minutes.
- Groups (Family, Kids, Church…) with a cost breakdown and a group filter.

## Data

Stored in the Ridgeline Supabase project in three tables, `xmas_gifts`, `xmas_users` and `xmas_cfg`. Nobody can read them directly; the page only reaches them through the `xmas_*` database functions, which check the passcode and leave out surprises for whoever is signed in.

## Hosting

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.

## Add to Home Screen

On iPhone, open the site in Safari → Share → Add to Home Screen.
