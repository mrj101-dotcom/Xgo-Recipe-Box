# Xgo Recipe Box — v100.0

An original single-file recipe box with 12 starter Aussie recipes. Inspired by the Meal Planner / Shopping Hub Local work: the same save-locally and list-building idea, applied to recipes instead of apps or meals. Single-purpose only: recipe storage, local only, demo recipes — not health or diet advice, not a meal planner, not a shopping app.

## The 12 starter recipes (demo only)

1. **Classic Aussie Meat Pie** — Main, 60 min, serves 4, Medium
2. **Lamingtons** — Baking, 45 min, makes 16, Medium
3. **Pavlova with Passionfruit and Berries** — Dessert, 90 min, serves 8, Medium
4. **Campfire Damper** — Bread, 40 min, serves 6, Easy
5. **Barbie Lamb Chops with Lemon and Rosemary** — BBQ, 25 min, serves 4, Easy
6. **Roast Pumpkin Soup** — Soup, 55 min, serves 4, Easy
7. **Anzac Biscuits** — Baking, 30 min, makes 24, Easy *(added v81–v90)*
8. **Sausage Rolls** — Main, 45 min, serves 8, Medium *(added v81–v90)*
9. **Choc Ripple Cake** — Dessert, 20 min, serves 8, Easy *(added v81–v90)*
10. **Vegemite and Cheese Scrolls** — Bread, 50 min, serves 12, Medium *(added v81–v90)*
11. **Garlic Prawns** — BBQ, 20 min, serves 4, Easy *(added v81–v90)*
12. **Sweet Corn and Bacon Soup** — Soup, 35 min, serves 4, Easy *(added v81–v90)*

Each recipe has a short description, difficulty, tags, an ingredient list and numbered method steps. The recipes are Xgo's own simple write-ups of classic Aussie dishes; no branding, logos or text are copied from any cookbook, brand or website.

## Features

- **Search** — by recipe name, ingredient or tag (e.g. `lamington`, `pumpkin`, `beef`, `quick`), debounced to 150 ms.
- **Filter by category** — All, Main, Baking, Dessert, Bread, BBQ, Soup; plus a tag filter, an "Under 30 min only" filter, and a favourites-only view.
- **Sort** — by name A–Z, quickest first, serves (most first), most cooked first, or recently added first.
- **Recipe detail** — tap a recipe card to see ingredients and method, with tags and cooked history.
- **Servings scaler** — ½× / 1× / 2× in the detail view; scales the number at the start of each ingredient (including fractions such as ½ and 1 3/4) and the serves count.
- **Your own recipes** — add, edit, duplicate and delete recipes of your own (name, category, difficulty, time, serves, tags, description, ingredients and steps, one per line). Saved locally in the browser only (`xgo_recipe_box_custom_v100`). Editing a demo recipe saves your edited copy and leaves the demo original unchanged. Delete has a one-step Undo; "Reset to demo recipes" restores the 12 demos.
- **Cooking mode** — one step at a time with Previous / Next, tick-a-step-done, and progress ("Step 2 of 7"), plus a simple on-device kitchen timer (minutes, start / pause / reset, mm:ss display).
- **Cooked history** — "Mark as cooked" records a count and last-cooked date per recipe (local only); recently viewed shows your last 5 recipes; "Surprise me" opens a random recipe.
- **Favourites** — star a recipe on its card or in the detail view; saved locally in the browser only (`xgo_recipe_box_favs_v1`), with a favourites-only view. Nothing is sent anywhere.
- **Shopping list** — add a whole recipe's ingredients from its card or its detail view; items already on the list are not added twice. Add your own items, tick items off, tick/untick all, remove single items, or clear the list. Copy the list or save it as a `.txt` file. Saved locally in the browser only (`xgo_recipe_box_list_v1`), with a live "X items · Y ticked" count.
- **Back up your recipes** — export all recipes as `.json` or `.txt`, export a single recipe as `.txt`, copy a recipe as text, and import a Recipe Box `.json` file (read with FileReader, in this browser only — nothing is uploaded). Imported files are validated: only entries with a name, ingredients and steps are added.
- **Display & access** — dark-mode toggle and larger-text toggle (both saved locally), skip link, aria-live result/list counts, keyboard shortcuts (`/` focuses search, `Esc` closes a recipe), focus handling, reduced-motion support, and a print stylesheet that hides the header, search, filters and buttons so only the recipe / list prints.
- **Demo log** — capped at 30 on-screen entries ("Demo log · simulated entries only", with Clear button), logging searches, recipe opens, favourites, shopping-list adds/clears, cooking, timers, exports and imports. Simulated entries only; no live data.

## Honest limits

Demo recipes only. This is not diet or nutrition advice, and it does not replace advice from a health professional. No nutrition, calorie or health claims are made anywhere in the app. Check every ingredient for allergies and dietary needs before cooking, and check cooking times and temperatures with your own oven and stove, as they vary. Quantities are a starting point: adjust to taste and to how many people you are feeding. No live data, no account, no sync — favourites, your own recipes, cooked history and the shopping list stay on the device that saved them. The kitchen timer does not keep running if you close the page.

## Files

- `index.html` — the whole app, single file, works offline. Open it in a browser.
- `README.md` — this file.

## Test

jsdom functional tests, **69/69 passed, 0 JS errors** (test script in `/tmp/recipe-v100-test/test.js`, jsdom 31.0.1 from `~/workspace/test-v130/node_modules`): page loads with 12 recipe cards and "12 of 12"; search `lamington` → 1, `pumpkin` → 1, no-match shows the empty message; category Dessert → 2, tag `quick` → 2, under-30-min → 4; sort by time / serves; detail opens Lamingtons with 10 ingredients and 7 steps; servings scaler 2× (125 g → 250 g butter, Serves 32), ½× and 1× restore; cooking mode start / next / prev / tick-done / exit; kitchen timer start 5:00 / pause / reset; mark as cooked → "Cooked 1 time"; favourite saved in localStorage, favourites-only shows 1, show-all restores 12; shopping list add (10 items, dedupe on re-add), custom item, tick-all / untick-all, copy and export list, tick-one persists; copy and export single recipe; duplicate → 13 cards; add own recipe → 14 cards and saved in localStorage; search finds the custom recipe; edit pre-fills and renames; delete → 13 cards with Undo, undo restores 14; export all `.json` (v100.0 filename, 14 recipes) and `.txt`; import a `.json` file adds a recipe (15 cards); dark-mode and larger-text toggles persist; random recipe opens a detail; `Esc` closes the detail; clear list empties it; clear demo log; reset to demo → 12 cards with custom recipes cleared; skip link, aria-live, 44px targets, responsive and reduced-motion CSS, print stylesheet, no external resources / fetch. `node --check` PASS on the extracted inline script.

Earlier versions: re-tested after v1.3 (13 Dec 2026): 20/20 jsdom checks pass, 0 JS errors; `node --check` PASS (test script in `/tmp/peak-test-recipe.js`). Earlier: re-tested 13 Dec 2026 (Group C QA): 27/27 pass, 0 JS errors, after fixing one bug — the unguarded `scrollIntoView()` call in the detail view threw in environments without that method; now guarded.

## Version history

- **v100.0 (13 Dec 2026)** — Final polish decade (v91–v100): consistent spacing scale across the page, aligned cards/grids on a 375px phone and on desktop (single-column grid and full-width controls under 640px), footer version stamp (v100.0 in title and footer), "opened locally" note when opened as a local file (`file://`), final full test pass (69/69).
- **v91–v100** — Final polish (see v100.0 above).
- **v81–v90** — Six more demo recipes, taking the box from 6 to 12: Anzac Biscuits, Sausage Rolls, Choc Ripple Cake, Vegemite and Cheese Scrolls, Garlic Prawns, and Sweet Corn and Bacon Soup — each with tags, difficulty, ingredients and steps, all Xgo's own write-ups.
- **v71–v80** — Robustness: localStorage guards (corrupt or missing data falls back safely), v1 favourites/list keys kept so existing data carries over, new v100 keys for custom recipes / cooked history / recent / theme / text size, confirm before clearing the list, deleting a recipe or resetting to demo, and one-step Undo after a delete.
- **v61–v70** — Accessibility and display: dark-mode toggle and larger-text toggle (both saved locally, on top of `prefers-color-scheme`), skip link, aria-live counts, `/` to focus search and `Esc` to close a recipe, reduced-motion support, 44px touch targets kept.
- **v51–v60** — Discovery and history: "Mark as cooked" with count and last-cooked date, sort by most cooked, recently viewed (last 5), and "Surprise me" random recipe.
- **v41–v50** — Back up: export all recipes as `.json` or `.txt`, export / copy a single recipe as text or `.txt`, and import a Recipe Box `.json` file (FileReader, local only, validated — name, ingredients and steps required).
- **v31–v40** — Shopping list improvements: add your own items, tick-all / untick-all, copy list to clipboard, save list as `.txt`, and a live "X items · Y ticked · Z to get" count.
- **v21–v30** — Cooking mode: one step at a time with Previous / Next and tick-a-step-done plus progress, and a simple on-device kitchen timer (start / pause / reset, mm:ss, does not run after the page closes).
- **v11–v20** — Organisation: tags on every recipe with a tag filter, difficulty (Easy / Medium / Hard), "Under 30 min only" filter, and new sorts — serves (most first), most cooked first, recently added first.
- **v2–v10** — Your own recipes: add / edit / duplicate / delete with a form (name, category, difficulty, time, serves, tags, description, ingredients and steps, one per line), validation messages, saved locally; servings scaler (½× / 1× / 2×) that scales leading quantities including fractions; editing a demo recipe saves your copy and leaves the demo unchanged.
- **v1.3 (13 Dec 2026)** — Peak Performance upgrade — faster loading and smoother feel, no features changed. Single cached time formatter for the demo log (was a new Intl object per entry); favourites and shopping list cached in memory (was a localStorage JSON.parse per recipe card per render); search text precomputed per recipe; search input debounced to 150 ms (was a full grid + list rebuild on every keystroke); category chips built once with active class flipped in place; grid and shopping list built in a DocumentFragment and attached once (one reflow); favourite toggle now updates only the detail favourite button instead of rebuilding the whole detail view and re-logging the open. Single file, no external dependencies, 44px touch targets, glassy cards and demo log ("Demo log · simulated entries only") unchanged. Demo warnings and honest limits unchanged; no price change; nothing published.
- **v1.2 (13 Dec 2026)** — 2027-spec polish — glassy rounded cards (18px, soft shadows, backdrop blur), tighter header with SVG book icon, tabular numbers, neat SVG stars replacing ★/☆, 44px touch targets, focus-visible outlines, responsive phone/desktop layout, light/dark (`prefers-color-scheme`, `color-scheme: light dark`), and a capped (30) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging searches, recipe opens, favourites, shopping-list adds/clears and prints. Added explicit local-only privacy note. Demo warnings and honest limits unchanged; no price change; nothing published.
- **v1.1 (13 Dec 2026)** — Guarded the `scrollIntoView()` call in the recipe detail view so opening a recipe no longer throws in environments where that method is unavailable; no other changes.
- **v1.0 (13 Dec 2026)** — First release: 6 starter Aussie recipes, search, category filter, sort, detail view, favourites and shopping list, print view, local only.

Suggested price if listed on Gumroad: US$19. Suggested GitHub repo (private, after approval): `Xgo-Recipe-Box`.

Do not upload anything to GitHub or Gumroad until Joel says so.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
