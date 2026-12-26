# AGENTS.md: Space4x

How to work on this code as it is now. Plans, decisions, findings and design go in issues, pull requests and commit messages, not here. This file holds rules the code cannot show and where to start looking.

## The code is the ground truth

If something is unclear, find out from the code: grep for it, read it, run it. Do not infer it from a document, a name, or from what a game like this usually does. State what you checked. The reason behind a line is in `git log -S` and the issue it cites.

## Stack

SvelteKit 3 with Svelte 5 runes and strict TypeScript, built by `@sveltejs/adapter-static` as a single-page app (`ssr = false`), which the Tauri 2 shell in `src-tauri/` embeds.

- pnpm only; never npm, npx or yarn (`pnpm dlx` for one-offs). Commit `pnpm-lock.yaml`.
- Imports inside `src/` go through the `#lib/*` subpath import and name the file with its extension: `import { game } from '#lib/game/index.ts'`. SvelteKit 3 has no `$lib`.
- Runes (`$state`, `$derived`, `$effect`, `$props`), not `$:` or stores.

## Where to look

`gfx/index.ts`, `ui/index.ts` and `game/index.ts` re-export what another folder should use. Import from those, or from the one module you need. Paths are under `src/lib/` unless they say otherwise.

| Area | Starts at |
| --- | --- |
| Game state, clock, tick loop | `game/index.ts` |
| Simulation systems every screen relies on | `game/systems/` |
| Game data (JSON) and its gate | `game/data/index.ts`, `game/data/data.test.ts` |
| Economy: sites, flows, construction, research, market, grid, robots at work | `game/economy/index.ts` |
| Ships as game objects: builds, launches, orders, founding, supply runs | `game/ships/index.ts` |
| Ship design: stats, design errors, boosters | `game/shipdesign/index.ts` |
| Player's ship classes | `game/classes.svelte.ts` |
| Robot designs | `game/robots/index.ts` |
| Flight planning | `game/flight/index.ts` |
| Survey, suitability | `game/survey.svelte.ts`, `game/suitability.ts` |
| Catalogue records to map bodies | `game/asteroids.ts`, `game/moons.ts`, `game/comets.ts` |
| Which look a body draws with | `game/looks.ts` |
| Scripted players | `game/play.ts`, `game/playPath.ts`, `game/playJump.ts`, `game/playOuter.ts`, `game/playStages.json` |
| Saving | `game/save.ts`, `shell/session.svelte.ts`, `shell/saveManager.ts` |
| Planets and moons | `gfx/bodies/sphere.ts`, `gfx/bodies/looks/` |
| Asteroids, comets and irregular moons | `gfx/bodies/small/`, `gfx/bodies/rock/` |
| Top-down ships, stations, craft | `gfx/topdown/` |
| Pixel icons, officer portraits | `gfx/icons/`, `gfx/portraits/` |
| Shared primitives, window manager, layout check, formatting | `ui/` |
| App shell: top bar, menus, keyboard, URL states, desktop bridge | `shell/` |
| Screens, their icons and F keys | `screens/list.ts`; one folder a screen |
| Mock world data | `game/mock/<domain>.ts` |
| Global stylesheet | `src/app.css` |
| Approved interface, design sketch, map and ship art reference | `mockup/`, `mockup/sketch/`, `mockup/scenes/` |

## Conventions

- No comments anywhere: not in code, config or tests. Use clearer names, smaller functions, or a test.
- Build only what is named, by the owner, the issue or the validated mockup (`mockup/sketch/`). Implementing an issue, take every figure, label, rule and screen element from the issue and the mockup; where they leave something open or contradict each other, leave that part out rather than guess, keep the rest working, and list it as open on the issue. Do not ask the owner what the issue or mockup already answers. Designing in a mockup, a mechanic, building, screen element, figure, name, number or rule nobody asked for is a question first. Removing or renaming something nobody named is left out the same way. Claude sessions get this rule on every prompt from `.claude/hooks/ask-first.txt`.
- One home for each task. Every action and every figure belongs to one screen or tab, and only that one offers it: Construction queues buildings, Production runs and switches groups, Research assigns labs and scientists, the Shipyard queues ships, Stockpiles shows stock. Another screen may show a tile that opens the home, never a second copy of its control. Before adding a control or a figure, search for where it already lives.
- A grouping on screen follows a distinction the game models. Where something stands is the site, chosen in the site list; what kind it is, the kind filter. No section or category exists that the simulation does not.
- Management screens are icon tiles with names, a card for the selected tile, tooltips with a description and the numbers, and one unit per quantity (tonnes, MW, kN, people in millions, rates a day or a year), as in `mockup/ui/`. Tables only where a long list of like rows cannot be tiles.
- Icons, not text, for screen buttons and status values; no gaps; nothing laid over the map except the windows; one Selection window for whatever is selected; screen buttons switch whole screens, never popups.
- The tokens (`--bg`, `--panel`, `--accent`, `--hot`, `--cool`, ...) and class names of `src/app.css` are the look; use them rather than new colours or fonts. Edges are `--edge`: a selected tile differs by its background, not its edge.
- Commit messages say why and how the change was verified.

### Text

- Never render an internal identifier to the player; show a human label: `materialName`, `buildingName`, `componentName`, `iconName`, `game.placeName`, `siteKind`.
- No explanatory copy. A heading is a name, not a sentence; no subtitles, disclaimers, instructions, restated rules or caveats, on screen or in a tooltip. Show figures, states and warnings, and a warning only while it applies. An empty list is empty, not a sentence. If a mechanic needs words to be understood, the screen is missing a figure or a tracker.

## Game and gallery

Nothing mock is shown in the game build. `VITE_SPACE4X_GALLERY=1` selects the gallery build, which shows everything; `gallery` from `#lib/shell/mode.ts` is the only reader of it.

- New mock content (a scene, a list, a button) is wrapped in `gallery`, so the game build never renders it, and carries a "mock scene" tag (`.tag`).
- Every entry in `screens/list.ts` carries `mock`. Making a screen real is changing it to `false`, nothing else. A URL naming a mock screen opens the map in the game.
- Vitest runs with the gallery on; `shell/mode.test.ts` covers the game mode. The top bar has no room for another tag at 1440 px.

## Reuse

Never copy a primitive into a screen; if one is missing something, extend it. `/dev/primitives` and `/dev/tiles` (gallery build) show them, and `/dev/portraits`, `/dev/planets` and `/dev/bodies` the art.

| Need | Use |
| --- | --- |
| Screen frame and columns | `ScreenGrid`, `Stack`, `Split` |
| A framed box, a docked window | `Panel`, `Window` with `Desk` |
| A long list of like rows | `Table` |
| Term and value list, sub-tabs | `DefList`, `Tabs` |
| Picture from a pixel framebuffer | `CanvasView` (fits its frame), `PixelCanvas` (fixed size) |
| Item tiles and their grid | `Tile`, `TileGrid`, `PixIcon` |
| The card of a selected item | `Card`, `CardSection` |
| Costs, recipes, have and need | `IconList` |
| Filters | `FilterChips` |
| Small status, a bar, a figure box | `Pill`, `Meter`, `Pct`, `Bar`, `Stat` |
| A glyph, an officer's face | `Icon`, `Portrait` |

- Tooltips: the `tip` prop, or `use:tooltip` on any other element. Build strings with `tipText`, `dim`, `warn`; `materialTip`, `buildingTip`, `componentTip` and `iconTip` give the name and description and append your lines.
- Numbers: `fmt` (`ui/format.ts`). The game holds SI base units (kg, kW, N, seconds); `fmt` converts for the screen. Rates follow `ui.period`.
- Economy tabs read the pure selectors in `screens/economy/model.ts`, tooltips in `tips.ts`, and share `StockTile`, `GroupTile` and `TabBody`.
- An officer shows the portrait from `portraitSpec(officer, game.time)`, never a face of its own. Give a `PortraitSpec` a `rolledAt`, or the face changes when age or rank does.
- Every ship outside the System map is drawn from its class design through `gfx/topdown/`. A drawing costs time per covered pixel: draw small ships with `drawShipIcon`, not at a true scale that covers the screen many times over.
- Canvases draw from the frame bus; call `requestRender()` after a change that must show before the next tick, and finish a drawing with `fb.present()`. Never smooth or scale a canvas any other way: WebKitGTK filters a canvas scaled with CSS whatever `image-rendering` says.

## Adding a system

A system is a function `(game, dtSeconds) => void` that `game.advance` calls on every tick. A screen's simulation goes in `screens/<id>/system.ts`:

```ts
import { registerSystem } from '#lib/game/index.ts';
import { projects } from './projects.svelte.ts';

registerSystem('research', (_game, dt) => {
  for (const p of projects) p.done = Math.min(1, p.done + p.rate * dt);
});
```

`screens/index.ts` loads every `screens/*/system.ts`, so nothing shared needs editing. Registering a name again replaces the earlier function. Systems run in the order registered: `orbits` and `contacts` first; `economy` runs the economy and then the ships.

1. Keep the simulation pure TypeScript that imports no screen; the screen only registers it.
2. Make a long step give the same result as many short ones; end segments at the events inside it.
3. New `$state` the system mutates goes into saving (see Saving).
4. Test with vitest by building a `new Game()` and calling `advance`.

A top bar chip is registered with `registerStatus(id, ...)` from the same file, its id in `STATUS_IDS`. Read the state the chip describes; never store a chip's value.

## Adding a screen

Each screen owns one folder, `screens/<id>/`: its components, drawing code, mock data and system. Do not edit another screen's folder or shared files to make room for yours.

1. Add its entry to `screens/list.ts` with `mock: true` until it is real.
2. Write `Screen.svelte` with `ScreenGrid` as its root, which renders `<main class="screen" data-screen="<id>">` where the layout check looks for it. A screen that still renders `<Placeholder` has its layout states skipped.
3. Keep state that must survive a screen switch in a module-level `$state` in the folder: only the map stays mounted. A tab's selection belongs there too, not in the component.
4. URL parameters are applied once at load, not on mount: export `applyXParams(params)` from the state module and call it from `screens/params.ts`. After that the module state wins.
5. Add its layout states to `tests/states.ts`; a state that needs a mock site also goes in `SITE_QUERIES`.

## Adding data

Data is JSON in `game/data/`, with no logic in it, so that a Rust simulation can read the same files. Ids are `snake_case` and unique across materials, buildings, components, recipes and robot parts. Amounts are kg unless the material has a `unit`; compute is a rate in EFLOP/s, never stockpiled.

- Every figure has a working `source` URL or is flagged `estimated`. Missing numbers are estimated and flagged, never invented.
- Scarcity comes from physics, geology and industry only; politics never restricts supply.
- `research` names the project that opens a record (0: open from the start). With the tags of that project, its transitive `requires` and tag 0, everything it opens can be made.
- `thin: true` marks the thin path: a thin record uses only thin materials.
- A new project number goes at the end; `requires` names lower numbers only, and `subject` is one of `subjects.json`.

1. A material: `materials/<category>.json`, or `<category>-<part>.json` once it outgrows about 400 lines. It needs `sources` (body, how, extraction building) or a recipe that makes it.
2. A recipe: `recipes/<group>.json`. Its building must open no later than it does. `estimated: false` only for a balanced reaction or a standard composition stated in `reaction`; no recipe creates mass.
3. A building: `buildings/<kind>.json`, with where it stands, cost, workers, and build points with source and basis.
4. A new material, building or component gets an icon (see Adding an icon); give a material its colour, or its hue follows its position in the category.
5. Earth's starting counts in `earth.json` follow the rule its `sizing` block states. Change a count and keep the rule, or change the rule there.
6. Body records: before adding or correcting an asteroid, moon or comet, read [the estimation rules](https://github.com/bk-bf/Space4x/issues/13#issuecomment-8087366973). The hand-made bodies stay in `game/mock/bodies.ts`.
7. Run `node tools/remote/run.mjs pnpm exec vitest run src/lib/game/data` until green.

## Adding a ship or robot part

Ship part:

1. A record in `components.json`: kind (`COMPONENT_KINDS` in `shipdesign/catalogue.ts`), `builtAt`, `cost`, `research`, `design` figures with `basis`, `source`, `estimated`; an engine also has `performance`.
2. A new behaviour or design error goes in `shipdesign/stats.ts`, its figures on the screen in `screens/classes/figures.ts`; a boost line that acts on it in `shipdesign/boosts.ts`.
3. Map it to the top-down drawing in `designSpec` (`shipdesign/art.ts`).
4. Add its icon, then run the data, shipdesign and icon tests.

A robot part is a record in `robots.json` `parts`; its figures are read through `robotStats` in `game/robots/`.

## Adding an icon

1. Draw it for its data id in `gfx/icons/materials.ts`, `buildings.ts` or `components.ts`. An unknown id is drawn as a generic shape, so nothing fails visibly.
2. Add its hash to `mockup-hashes.json` only if the mockup has the same drawing.
3. `icons.test.ts` lists exactly the ids without their own art: take yours off the list, or add a new record that has none yet.

Interface glyphs are `ICONS` in `gfx/icons.ts`, drawn by `Icon`.

## Traps

- Change the economy only through `economy/actions.ts` and `programmes.ts`, then call `touch()`, which drops the cached `flowsOf(site)` every screen reads.
- Edit ship and robot designs only with their edit functions, which return new objects: sprites and stats are cached on the object, and a locked design comes back unchanged.
- The class registry starts empty and has no premade classes; every reader copes with that. A screen that keeps a class in use registers `registerClassUse`.
- `game.world.fleets` and their orders are mock data that nothing moves. Real ships are `ships.vessels`.
- A colony is a body with `colony: true` and an economy site whose `worldBody` is its id; add both together.
- A site's `worldBody` is a body id or a jump point id: name it with `game.placeName(id)` and find its system with `game.placeSystem(id)`, never `game.body(id)` alone.
- In `game.selection`, `site` is a mock map site and `base` an economy site.
- Which body is small (rock renderer) is `smallBodyOf(body)`; never branch on the planet type.
- Everything drawn moves with `game.elapsed` only, and nothing is random per frame: a paused map is served from the frame cache.
- Looks bake lazily and draw a flat disc until then; a test or bench that reads pixels calls `bakeNow` or `bakeWanted` first.
- The sphere and rock renderers shade a row at a time (`gfx/bodies/surface.ts`). A shader call per pixel made the planets measurably slower.

## Saving

A save holds everything the simulation changes, so a loaded game runs on exactly as the original.

- A new module-level `$state` that the simulation mutates goes into `SaveData`, `resetGame` and `restore` in `game/save.ts`, and `save.test.ts` stays green. Mock data and most screen state are not saved.
- There is no migration. When the saved shape or its meaning changes, raise `SAVE_VERSION`; a save of another version is deleted on load and an event says why.
- A URL with a test or scenario parameter (listed in `shell/session.svelte.ts`) neither loads nor autosaves.

## Tests and gates

`pnpm check` runs only the legs the change needs, `pnpm check:all` all of them. `tools/ci/scope.json` maps paths to legs for both the local gate and CI; a docs-only change runs none. `node --test 'tools/ci/*.test.mjs'` tests the selection.

`pnpm check`, `pnpm check:all`, `pnpm test` and `pnpm test:layout` go through `tools/remote/run.mjs`. On ubuntuserver, or with `CI=true`, they run in place; anywhere else they send the committed `HEAD` there and never fall back to the local machine, so commit first. It forwards `SPACE4X_*`, `VITEST_*`, `SHOTS`, `SIZE` and `PORT`; `SPACE4X_FETCH=<dir>` copies a directory back. Playwright picks a free port unless `PORT` is set.

- **The layout test is the gate for UI work.** `tests/layout.spec.ts` loads every state of `tests/states.ts` at 1440x900 (`SIZE=w,h` overrides) with `?check` and fails with the messages of `ui/layoutCheck.ts`.
- For a change to layout or behaviour, also look at the result: `SHOTS=<dir> pnpm test:layout`, then open the PNGs next to the mockup in the same state.
- Playwright has two projects, `game` and `gallery`; `playwright.config.ts` says which specs each runs.
- `tests/outpost.spec.ts` plays a new game to a founded Moon outpost by clicks alone; keep it passing when a screen on that path changes.
- `tests/interaction.spec.ts` covers the clock, screens and windows; `tests/primitives.spec.ts` the primitives and icon set; `tests/save.spec.ts` saving.
- `game/play.test.ts` plays every stage with the scripted players and takes minutes. A change to costs, rates or flights moves its dates; the players in `game/play*.ts` have to keep reaching every stage.
- `?test` in a dev build puts a test API on `window.space4xTest`; `?scenario=<name>` seeds a state for tests.
- `pnpm check:tauri` is `cargo fmt --check` and clippy with warnings as errors; it needs Rust and the WebKitGTK 4.1 development files.

## Branches and promotion

`dev` is the default branch: features and fixes land on it through pull requests (a feature of ten commits or more) or direct commits (everything smaller). `main` moves only by `pnpm promote`, after a playtest of `dev` in the desktop app. Branch from `dev`, open pull requests against `dev`, and never push `main`.

- `pnpm promote --list` shows what `dev` has that `main` lacks.
- `pnpm promote` merges `dev` onto `main` as `promote/main`, waits for `promote.yml` (`pnpm check:all` and `pnpm build`) and prints the playtest steps.
- `pnpm promote --push` pushes the green candidate to `main`.

## Desktop build and runners

The game is played as a Tauri 2 app; `./launch.sh` builds what changed and opens it, `--dev` runs it on the vite dev server, `--gallery` builds the gallery with storage of its own, `--stop` closes it.

- The window runs as the user unit `space4x-window`; `journalctl --user -u space4x-window` is its log.
- `SPACE4X_QUERY` opens the window on a URL query: `SPACE4X_QUERY='zoom=system&bench=90' ./launch.sh` runs the map bench and logs its `BENCH` line. WebKit rounds `performance.now()` to whole milliseconds, so its frame times are coarse.
- `deploy/runner/setup.sh` registers a CI runner in `.ci/runners/<n>` of the checkout it is run from. `.ci/` is ignored globally; never `git clean -x` without `-e .ci`.
