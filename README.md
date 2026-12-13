# Xgo Recipe Box — v1.3

## Changelog
- v1.3 (13 Dec 2026): Peak Performance upgrade — faster loading and smoother feel, no features changed. Single cached time formatter for the demo log (was a new Intl object per entry); favourites and shopping list cached in memory (was a localStorage JSON.parse per recipe card per render); search text precomputed per recipe; search input debounced to 150 ms (was a full grid + list rebuild on every keystroke); category chips built once with active class flipped in place; grid and shopping list built in a DocumentFragment and attached once (one reflow); favourite toggle now updates only the detail favourite button instead of rebuilding the whole detail view and re-logging the open. Single file, no external dependencies, 44px touch targets, glassy cards and demo log ("Demo log · simulated entries only") unchanged. Demo warnings and honest limits unchanged; no price change; nothing published.
- v1.2 (13 Dec 2026): 2027-spec polish — glassy rounded cards (18px, soft shadows, backdrop blur), tighter header with SVG book icon, tabular numbers, neat SVG stars replacing ★/☆, 44px touch targets, focus-visible outlines, responsive phone/desktop layout, light/dark (`prefers-color-scheme`, `color-scheme: light dark`), and a capped (30) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging searches, recipe opens, favourites, shopping-list adds/clears and prints. Added explicit local-only privacy note. Demo warnings and honest limits unchanged; no price change; nothing published.
- v1.1 (13 Dec 2026): guarded the `scrollIntoView()` call in the recipe detail view so opening a recipe no longer throws in environments where that method is unavailable; no other changes.

An original single-file recipe box with 6 starter Aussie recipes. Inspired by the Meal Planner / Shopping Hub Local work: the same save-locally and list-building idea, applied to recipes instead of apps or meals.

## The 6 starter recipes (demo only)

1. **Classic Aussie Meat Pie** — Main, 60 min, serves 4
2. **Lamingtons** — Baking, 45 min, makes 16
3. **Pavlova with Passionfruit and Berries** — Dessert, 90 min, serves 8
4. **Campfire Damper** — Bread, 40 min, serves 6
5. **Barbie Lamb Chops with Lemon and Rosemary** — BBQ, 25 min, serves 4
6. **Roast Pumpkin Soup** — Soup, 55 min, serves 4

Each recipe has a short description, an ingredient list and numbered method steps. The recipes are Xgo's own simple write-ups of classic Aussie dishes; no branding, logos or text are copied from any cookbook, brand or website.

## Features

- **Search** — by recipe name or ingredient (e.g. `lamington`, `pumpkin`, `beef`).
- **Filter by category** — All, Main, Baking, Dessert, Bread, BBQ, Soup.
- **Sort** — by name A–Z or quickest first.
- **Recipe detail** — tap a recipe card to see ingredients and method.
- **Favourites** — star a recipe on its card or in the detail view; saved locally in the browser only (`xgo_recipe_box_favs_v1`), with a favourites-only view. Nothing is sent anywhere.
- **Shopping list** — add a whole recipe's ingredients from its card or its detail view; items already on the list are not added twice. Tick items off, remove single items, or clear the list. Saved locally in the browser only (`xgo_recipe_box_list_v1`).
- **Print view** — "Print this recipe" in the detail view and "Print shopping list" both use the browser print function; the print stylesheet hides the header, search, filters and buttons so only the recipe / list prints.

## Honest limits

Demo recipes only. This is not diet or nutrition advice, and it does not replace advice from a health professional. No nutrition, calorie or health claims are made anywhere in the app. Check every ingredient for allergies and dietary needs before cooking, and check cooking times and temperatures with your own oven and stove, as they vary. No live data, no account, no sync — favourites and the shopping list stay on the device that saved them.

## Files

- `index.html` — the whole app, single file, works offline. Open it in a browser.
- `README.md` — this file.

## Test

jsdom functional tests, 19/19 passed originally (test script in `/tmp/test-recipe-box.js`, jsdom from `~/workspace/test-v130/node_modules`): page loads with 6 recipe cards; search `lamington` → 1 result (Lamingtons) and `pumpkin` → 1 result; a search with no match shows the empty message; category filter Dessert → 1 result (Pavlova); sort by time puts Barbie Lamb Chops (25 min) first; detail view opens for Lamingtons with 10 ingredients and 7 steps; favourite is saved in localStorage, favourites-only shows 1 recipe and turning it off restores 6; adding Lamingtons' ingredients adds 10 items to the shopping list, adding them again adds none (dedupe); ticking an item off persists in localStorage; clearing the list empties it; print buttons are present and the "not diet or nutrition advice" disclaimer is present, with no calorie / weight-loss claims in the page text. `node --check` passed on the extracted inline script.

Re-tested after v1.3 (13 Dec 2026): 20/20 jsdom checks pass, 0 JS errors; `node --check` PASS on the extracted inline script (test script in `/tmp/peak-test-recipe.js`, jsdom from `~/workspace/test-v130/node_modules`). Earlier: re-tested 13 Dec 2026 (Group C QA): 27/27 pass, 0 JS errors, after fixing one bug — the unguarded `scrollIntoView()` call in the detail view threw in environments without that method; now guarded. Version bumped to v1.1 (footer + README).

Suggested price if listed on Gumroad: US$19. Suggested GitHub repo (private, after approval): `Xgo-Recipe-Box`.

Do not upload anything to GitHub or Gumroad until Joel says so.
