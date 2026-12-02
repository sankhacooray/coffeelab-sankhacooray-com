# Coffee Lab — coffeelab.sankhacooray.com

Single-file HTML5 app (`index.html`, no build, no framework). GitHub Pages: pushing `main` deploys.
Follows the `ui-ux-style` skill (PRINCIPLES.md), especially rules 33/36 (nothing scrolls, page instead)
and 37 (low cognitive load: phases, visual forms, details behind ⓘ).

## Layout
- App bar: brand · phases **Learn | Make | Taste** · search · settings gear · theme switch · CTA "Pour a random coffee".
  Internal phase ids are `pick` / `build` / `taste`.
- Left pane (`.cupside`): verdict (fixed height so the cup never moves) · cup scene · tabs pinned at the bottom
  **Ingredients | Brew guide | Nutrition** (`.cup-views .cv`, one at a time).
- Narrow screens (<900px): the cup is the hero. Stage on top (`.stagebox`: verdict, cup scaled with CSS `zoom` by
  `sizeCupColumn`, layer names left of the cup from `drawCallouts`, three chips `#cupchips` right of it), phase tray
  below. The chips open Recipe / Brew / Nutrition as a sheet (`#sheet`, `setSheet`, `body.sheet-open`) placed exactly
  over the tray by `placeSheet`. Learn: one-line family strip, picture tiles, swipe to page (`onSwipe`). Taste on tall
  screens shrinks the stage to a strip; under 480px high the stage and tray sit side by side.
  On wide screens `.stagebox` and `.sheet` are `display: contents`, so the desktop layout is untouched.
- Right pane: Learn = family pills + drink tiles · Make = 7 stage tabs + ingredient tiles · Taste = "Taste profile" radar
  (draggable target profile) + "Inside your profile" suggestions.
- Knowledge = full view (`#know`, `body.on-know`, phase id `know`), wide screens only (tab hidden under 900px). Topic pills,
  fact cards (`KNOW`) with numbered citation chips, and a References topic listing `REFS`; paged with `fitPages`.
- Settings = full view (`#settings`, `body.on-settings`), opened by the gear; Units + Blend names.

## Data (treat as data — don't change without asking)
`INGREDIENTS`, `STAGES`, `COFFEES` (recipe = parts, 1 part ≈ 30 ml). Derived tables added later, all estimates:
`CUPS` (sizes), `SERVE`/`cupTemp`/`prepTemp` (°C), `TASTE` + `AXES` (WCR lexicon axes, sources in the Taste ⓘ),
`KCAL`, `NUTRI` (USDA/labels; EFSA caffeine, WHO sugar guides), `NAME_SLOTS` + `blendName()` (systematic names
for custom cups: `[Iced] [Spiked] [Flavour] [Milk] [Shots] Base [Style] [Topping]`).
Research pass (2 Dec 2026): recipes, notes, `KCAL`, `NUTRI`, caution wording, ristretto taste scores and the layer order
(`density`: sugar, syrups, milks, coffee, water, spirit, floaters) were cross-checked against published sources. Every source is
in `REFS` (Vancouver style) and every fact card in `KNOW` cites them by id. A new or changed number needs a `REFS` entry whose
DOI or URL was checked (Crossref for DOIs), and a card worded no stronger than the source; unverified values are labelled estimates.
Invariants: no preset is ever flagged by `clash()` against its own ingredients; `blendName()` never equals a famous
coffee for a cup that isn't one.

## No-scroll machinery
- `fitPages(root, pager, key)` pages grid tiles (drinks, ingredients, matches); `data-stretch` grows rows to fill.
- `fitCupView()` pages the left-pane lists (total/serve rows pinned; nutrition folds warnings into "+N more").
- ResizeObservers re-fit on size changes; `#scn-footer` reserves the shared footer's final height (56/52px).

## Storage
`localStorage["coffeelab-settings"]` = `{temp, vol, energy, chart, target}`; theme uses the network-wide `sc-theme`.
The settings view warns that clearing site data resets them.

## Deploy checklist
1. Bump `CACHE` in `sw.js` (`coffeelab-vN`) on every release, or installed PWAs keep the old page.
2. Commit + push `main`, then `curl -s "https://coffeelab.sankhacooray.com/?nc=$RANDOM"` until the new markup shows.
3. Before pushing, verify with headless Chrome iframes at 1352×690, 1280×640, 1920×1080, 820×1180, 500×900,
   390×844, 375×667, 360×740: no page scroll, no `.cv`/phase overflow, no cut tiles. Disable transitions in
   test frames (`*{transition:none!important}`) — headless virtual time freezes them and fakes bugs.
   Never bind a local test server inside 4710–4779 (reserved); 8743 has been used.

## Lighthouse
<!-- lighthouse-optimized: 2026-10-31 -->
- Baseline (mobile): performance 84, accessibility 96, best-practices 100, SEO 100.
- Fixed: pager dots (`.pager`, `.lpager`) now sit on a 24px pitch so each 9px dot has a clear 24px tap circle (dot size and pager height unchanged; fit-check passed at all 8 sizes); `sw.js` cache → v15.
- Left: inline JS/CSS "minify" (no build step; single-file by design), GitHub Pages cache TTL (can't set headers), gtag/analytics/footer findings handled centrally.
