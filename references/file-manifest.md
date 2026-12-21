# File manifest — bilalgursen/liquid-glass @ eb79ea775ff7f099145a2731c4468dc756337fbf

Reference commit: **`eb79ea775ff7f099145a2731c4468dc756337fbf`** (`eb79ea7`, "Merge pull request #157 from bilalgursen/fixes-150-154", committed Wed 2026-12-16 00:38 +03:00). Upstream: https://github.com/bilalgursen/liquid-glass (MIT, © 2026 Bilal Abdullah Gürşen). Docs: https://liquidglass.onemorethink.dev

Raw file URL pattern (pinned): `https://raw.githubusercontent.com/bilalgursen/liquid-glass/eb79ea775ff7f099145a2731c4468dc756337fbf/<path>` · Tree: `https://github.com/bilalgursen/liquid-glass/tree/eb79ea775ff7f099145a2731c4468dc756337fbf/src/components/liquid-glass`

## How to install (pick one)

1. **shadcn CLI (preferred)** — whole kit: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/liquid-glass.json` (writes `components/liquid-glass/`, adds `@ui-sdk/core@0.1.0-beta.13` and `@ui-sdk/react@0.1.0-beta.13`). Never `@latest` (the docs pin `shadcn@4.24.1`).
2. **By hand** — copy `src/components/liquid-glass/` (the files below) byte for byte into the project as `components/liquid-glass/` (e.g. `src/components/liquid-glass/`), then `npm i @ui-sdk/core@0.1.0-beta.13 @ui-sdk/react@0.1.0-beta.13`. Nothing else is needed: no CSS file, the components inject the rules they need (`GLASS_CSS`).
3. **Pinned raw download** (when the CLI cannot run): `curl -fsSL https://raw.githubusercontent.com/bilalgursen/liquid-glass/eb79ea775ff7f099145a2731c4468dc756337fbf/src/components/liquid-glass/<file> -o <dest>/<file>` for each row below; verify the git blob id with `git hash-object <file>` (first 10 hex shown).

The files import each other **only with relative paths**; the kit must not import `@/` or `#/` (the upstream build fails on that). The project itself needs an `@/` alias only for *its own* imports of the kit.

## Kit files — `src/components/liquid-glass/` (copy verbatim, do not edit)

| Path | Bytes | git blob | Relative imports | npm imports (besides react) | Registry items that ship it | Role |
| --- | ---: | --- | --- | --- | --- | --- |
| `src/components/liquid-glass/controls/Checkbox.tsx` | 6402 | `8ced9631ff` | `./glass/draw`, `./glass/physics`, `./glass/tokens`, `./glass/useGlassCanvas`, `./shared` | `@ui-sdk/react` | checkbox | Checkbox (Tick) + `useGlassCap`. |
| `src/components/liquid-glass/controls/Icon.tsx` | 2781 | `d6116c5512` | — | — | slider | Built-in tiny SVG `Icon` used by RangeSlider start/end icons. |
| `src/components/liquid-glass/controls/RangeSlider.tsx` | 9447 | `137ce1f941` | `../glass-counter`, `./glass/draw`, `./glass/physics`, `./glass/useGlassCanvas`, `./Icon`, `./shared` | `@ui-sdk/core`, `@ui-sdk/react` | slider | RangeSlider (Slide). |
| `src/components/liquid-glass/controls/Switch.tsx` | 7535 | `fdc662a988` | `./glass/draw`, `./glass/physics`, `./glass/useGlassCanvas`, `./shared` | `@ui-sdk/react` | switch | Switch (Flip). |
| `src/components/liquid-glass/controls/glass/draw.ts` | 2997 | `cc70babb4a` | — | — | slider, switch, checkbox | Canvas2D helpers: `roundRect`, `drawTrack`, `drawLabel`, `drawIcon`, `scaleOptics`, `fontFamily`. |
| `src/components/liquid-glass/controls/glass/physics.ts` | 4487 | `69dcbf1bde` | — | — | slider, switch, checkbox | Springs (`PRESS`, `HOVER_X`, `HOVER_Y`), `sliderOptics`, `pressedLens`, lerp/saturate helpers. |
| `src/components/liquid-glass/controls/glass/refractionMap.ts` | 3243 | `535ff29115` | — | — | (none) | `createRefractionMap`, `glassShapes` — not imported by any registry item at this commit (unused helper). |
| `src/components/liquid-glass/controls/glass/runtime.ts` | 35979 | `c5c609bafc` | `../../engine`, `./physics`, `./tokens` | — | slider, switch, checkbox | Second plain-WebGL2 renderer (own GLSL) for Switch/Checkbox/RangeSlider; `getGlassRuntime()`. |
| `src/components/liquid-glass/controls/glass/tokens.ts` | 1231 | `13ef5c159e` | — | — | slider, switch, checkbox | `glassTokens` light/dark colour set, `hexToRgb`. |
| `src/components/liquid-glass/controls/glass/useGlassCanvas.ts` | 1632 | `da4a31f679` | `./runtime`, `./runtime` | — | slider, switch, checkbox | `useGlassCanvas(spec)` hook binding a control to the runtime. |
| `src/components/liquid-glass/controls/shared.ts` | 1278 | `c0199dcf71` | — | — | slider, switch, checkbox | `Theme`, `useSyncedState`, `focusRing`, `useElementSize` for the controls. |
| `src/components/liquid-glass/dom-snapshot.ts` | 49642 | `4821d20115` | — | — | button, action-button, tabs, badge, slide-to-confirm, card, button-group, select, dropdown-menu, popover, menu, search, input, dialog, accordion, toast, carousel, sweep | `drawDom` / `drawAround`: paints a DOM subtree into Canvas2D so the lens can refract the page (backgrounds, borders, text, SVG, canvas, img/video, backdrop blur, masks). |
| `src/components/liquid-glass/engine.ts` | 181142 | `c2ce33a4d0` | — | — | button, action-button, tabs, badge, slide-to-confirm, card, button-group, slider, switch, checkbox, select, dropdown-menu, popover, menu, search, input, dialog, accordion, toast, date-reel, carousel, sweep | Shared WebGL2 engine: one context, GLSL lens shader, springs, constants (GLOW, LIGHT, SPRINGS, PULL, COHESION, BUD, GOOEY, MORPH, MENU, QUICK/tempo), `getGlassEngine()`. |
| `src/components/liquid-glass/glass-accordion.tsx` | 45203 | `48f8bd0133` | `./engine`, `./glass-button`, `./glass-layer` | `@ui-sdk/react` | accordion | GlassAccordion family (Expand/Part). |
| `src/components/liquid-glass/glass-action-button.tsx` | 17141 | `69229e4293` | `./glass-layer`, `./glass-sweep` | — | action-button | GlassActionButton (Merge). |
| `src/components/liquid-glass/glass-badge.tsx` | 9963 | `ec26e2d10f` | `./dom-snapshot`, `./glass-layer`, `./engine` | — | badge | GlassBadge (Flow). |
| `src/components/liquid-glass/glass-button-group.tsx` | 14027 | `30de0e1799` | `./engine`, `./glass-layer`, `./glass-popup` | `@ui-sdk/react` | button-group | GlassButtonGroup, Item, Separator, Text (Share). |
| `src/components/liquid-glass/glass-button.tsx` | 5187 | `fbb769ff2b` | `./engine`, `./glass-layer` | `@ui-sdk/react` | button, dialog, accordion, toast, carousel | GlassButton (Press). |
| `src/components/liquid-glass/glass-card.tsx` | 6273 | `bba543f616` | `./glass-layer` | — | card, menu, dialog | GlassCard (Hold). |
| `src/components/liquid-glass/glass-carousel.tsx` | 89883 | `f37101e260` | `./dom-snapshot`, `./engine`, `./glass-button`, `./glass-layer` | `@ui-sdk/react` | carousel | GlassCarousel family (Browse). Held back at this commit: source + demos exist, but no docs page / registry item is published. |
| `src/components/liquid-glass/glass-counter.tsx` | 13801 | `7c9d140e84` | — | — | tabs, slider | `GlassCounter` + `REEL`: number whose digits roll on drums (not glass). Used by RangeSlider value and Tabs. |
| `src/components/liquid-glass/glass-date-reel.tsx` | 35836 | `ed27d83432` | `./engine` | `@ui-sdk/react` | date-reel | GlassDateReel (Spin). |
| `src/components/liquid-glass/glass-dialog.tsx` | 16958 | `780c645a39` | `./glass-button`, `./glass-card`, `./glass-layer` | `@ui-sdk/react` | dialog | GlassDialog (Rise). |
| `src/components/liquid-glass/glass-dropdown-menu.tsx` | 7553 | `c95ede492c` | `./engine`, `./glass-popup` | `@ui-sdk/react` | dropdown-menu | GlassDropdownMenu (Open). |
| `src/components/liquid-glass/glass-gather.ts` | 28836 | `ac5262baa6` | `./dom-snapshot`, `./engine` | — | action-button, toast, sweep | `gatherPage`, `leanPage`, `warmLean`, `canGather`, `GATHER`: page effect (the page leans in / gathers toward a point) in its own WebGL2 context; used by Toast and Sweep. |
| `src/components/liquid-glass/glass-input.tsx` | 22162 | `759d4b6587` | `./glass-layer` | `@ui-sdk/react` | input | GlassInput, GlassInputError (Type). |
| `src/components/liquid-glass/glass-layer.tsx` | 73281 | `649c118763` | `./dom-snapshot`, `./engine` | — | button, action-button, tabs, badge, slide-to-confirm, card, button-group, select, dropdown-menu, popover, menu, search, input, dialog, accordion, toast, carousel | Building block `GlassLayer` (+ `GlassStyles`, `GlassSwap`, `GlassReveal`, `followGlass`, `GLASS_CSS`, `useGlassTempo`, types `GlassOptics`, `GlassMaterial`, `GlassDroplet`): the canvas glass behind a host element. Every glass component is built on it. |
| `src/components/liquid-glass/glass-lens.tsx` | 28320 | `ea9d2562a9` | `./dom-snapshot`, `./glass-layer`, `./engine` | — | tabs | Building block `GlassLens`: travelling lens for your own Radix/Tabs (radiogroup) markup; used by GlassTabs. |
| `src/components/liquid-glass/glass-menu.tsx` | 12086 | `ca1afd0900` | `./glass-card`, `./engine`, `./glass-popup` | `@ui-sdk/react` | menu | GlassMenu (Grow). |
| `src/components/liquid-glass/glass-popover.tsx` | 8241 | `87f79c6565` | `./engine`, `./glass-popup` | `@ui-sdk/react` | popover | GlassPopover (Unfold). |
| `src/components/liquid-glass/glass-popup.tsx` | 97265 | `488dabdf5b` | `./dom-snapshot`, `./engine`, `./glass-layer` | — | button-group, select, dropdown-menu, popover, menu | Building block `GlassPopupAnchor`, `GlassPopupSurface`, `GlassPopupText`, `useGlassPopup`: makes a popup one body of glass with the control that opens it (`stretch` / `morph` / `grow`). Base of Select, Dropdown Menu, Popover, Menu, Button Group menus. |
| `src/components/liquid-glass/glass-search.tsx` | 33279 | `71d361a4b7` | `./engine`, `./glass-layer` | `@ui-sdk/react` | search | GlassSearch (Find). |
| `src/components/liquid-glass/glass-select.tsx` | 4185 | `119ce50840` | `./engine`, `./glass-popup` | `@ui-sdk/react` | select | GlassSelect (Stretch). |
| `src/components/liquid-glass/glass-slide-to-confirm.tsx` | 52847 | `c955c15a19` | `./dom-snapshot`, `./glass-layer`, `./engine` | — | slide-to-confirm | GlassSlideToConfirm (Drag). |
| `src/components/liquid-glass/glass-sweep.ts` | 88052 | `769c2fdb4e` | `./dom-snapshot`, `./engine`, `./glass-gather`, `./glass-wave-model`, `./glass-wave-renderer` | — | action-button, sweep | `sweepPage`, `sweepFrom`, `pullPage`, `SWEEP`, `SWEEP_CSS`: turns the whole page behind a wave/band of colour. |
| `src/components/liquid-glass/glass-tabs.tsx` | 4155 | `ce0964e240` | `./glass-lens` | `@ui-sdk/react` | tabs | GlassTabs (Travel). |
| `src/components/liquid-glass/glass-toast.tsx` | 48248 | `08155ee118` | `./engine`, `./glass-button`, `./glass-gather`, `./glass-layer` | `@ui-sdk/react` | toast | GlassToaster + `toast()` (Arrive). |
| `src/components/liquid-glass/glass-wave-model.ts` | 25211 | `c67260b61f` | — | — | action-button, sweep | Wave/front/particle model for sweep (geometry, `waveFront`, `rimLumps`, `makeParticles`, `oklab`...). |
| `src/components/liquid-glass/glass-wave-renderer.ts` | 37977 | `5a1dbbc68f` | `./glass-wave-model` | — | action-button, sweep | `WaveRenderer` class + GLSL (BLUR, COPY, MAIN, DOT shaders) for sweep. |
| `src/components/liquid-glass/index.ts` | 2864 | `0703c1a102` | `./glass-button`, `./glass-action-button`, `./glass-tabs`, `./glass-badge`, `./glass-slide-to-confirm`, `./glass-card`, `./glass-button-group`, `./glass-lens`, `./glass-popup`, `./engine`, `./glass-counter`, `./glass-layer` | — | (only `liquid-glass`) | Barrel: re-exports the components that are imported from `@/components/liquid-glass`. |

Every `.tsx` file starts with `'use client'`; the `.ts` files (engine, model, renderer, snapshot, gather, sweep, index) are plain TypeScript.

## Registry items (shadcn) — `https://liquidglass.onemorethink.dev/r/<item>.json`

| Item | Title | Command | Dependencies | Files installed (relative to `components/liquid-glass/`) |
| --- | --- | --- | --- | --- |
| `liquid-glass` | Liquid Glass (everything) | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/liquid-glass.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | controls/Checkbox.tsx, controls/Icon.tsx, controls/RangeSlider.tsx, controls/Switch.tsx, controls/glass/draw.ts, controls/glass/physics.ts, controls/glass/runtime.ts, controls/glass/tokens.ts, controls/glass/useGlassCanvas.ts, controls/shared.ts, dom-snapshot.ts, engine.ts, glass-accordion.tsx, glass-action-button.tsx, glass-badge.tsx, glass-button-group.tsx, glass-button.tsx, glass-card.tsx, glass-carousel.tsx, glass-counter.tsx, glass-date-reel.tsx, glass-dialog.tsx, glass-dropdown-menu.tsx, glass-gather.ts, glass-input.tsx, glass-layer.tsx, glass-lens.tsx, glass-menu.tsx, glass-popover.tsx, glass-popup.tsx, glass-search.tsx, glass-select.tsx, glass-slide-to-confirm.tsx, glass-sweep.ts, glass-tabs.tsx, glass-toast.tsx, glass-wave-model.ts, glass-wave-renderer.ts, index.ts |
| `button` | GlassButton | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/button.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-button.tsx, glass-layer.tsx |
| `action-button` | GlassActionButton | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/action-button.json` | — | dom-snapshot.ts, engine.ts, glass-action-button.tsx, glass-gather.ts, glass-layer.tsx, glass-sweep.ts, glass-wave-model.ts, glass-wave-renderer.ts |
| `tabs` | GlassTabs | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/tabs.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-counter.tsx, glass-layer.tsx, glass-lens.tsx, glass-tabs.tsx |
| `badge` | GlassBadge | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/badge.json` | — | dom-snapshot.ts, engine.ts, glass-badge.tsx, glass-layer.tsx |
| `slide-to-confirm` | GlassSlideToConfirm | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/slide-to-confirm.json` | — | dom-snapshot.ts, engine.ts, glass-layer.tsx, glass-slide-to-confirm.tsx |
| `card` | GlassCard | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/card.json` | — | dom-snapshot.ts, engine.ts, glass-card.tsx, glass-layer.tsx |
| `button-group` | GlassButtonGroup | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/button-group.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-button-group.tsx, glass-layer.tsx, glass-popup.tsx |
| `slider` | RangeSlider | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/slider.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | controls/Icon.tsx, controls/RangeSlider.tsx, controls/glass/draw.ts, controls/glass/physics.ts, controls/glass/runtime.ts, controls/glass/tokens.ts, controls/glass/useGlassCanvas.ts, controls/shared.ts, engine.ts, glass-counter.tsx |
| `switch` | Switch | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/switch.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | controls/Switch.tsx, controls/glass/draw.ts, controls/glass/physics.ts, controls/glass/runtime.ts, controls/glass/tokens.ts, controls/glass/useGlassCanvas.ts, controls/shared.ts, engine.ts |
| `checkbox` | Checkbox | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/checkbox.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | controls/Checkbox.tsx, controls/glass/draw.ts, controls/glass/physics.ts, controls/glass/runtime.ts, controls/glass/tokens.ts, controls/glass/useGlassCanvas.ts, controls/shared.ts, engine.ts |
| `select` | GlassSelect | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/select.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-layer.tsx, glass-popup.tsx, glass-select.tsx |
| `dropdown-menu` | GlassDropdownMenu | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/dropdown-menu.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-dropdown-menu.tsx, glass-layer.tsx, glass-popup.tsx |
| `popover` | GlassPopover | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/popover.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-layer.tsx, glass-popover.tsx, glass-popup.tsx |
| `menu` | GlassMenu | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/menu.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-card.tsx, glass-layer.tsx, glass-menu.tsx, glass-popup.tsx |
| `search` | GlassSearch | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/search.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-layer.tsx, glass-search.tsx |
| `input` | GlassInput | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/input.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-input.tsx, glass-layer.tsx |
| `dialog` | GlassDialog | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/dialog.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-button.tsx, glass-card.tsx, glass-dialog.tsx, glass-layer.tsx |
| `accordion` | GlassAccordion | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/accordion.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-accordion.tsx, glass-button.tsx, glass-layer.tsx |
| `toast` | GlassToaster | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/toast.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-button.tsx, glass-gather.ts, glass-layer.tsx, glass-toast.tsx |
| `date-reel` | GlassDateReel | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/date-reel.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | engine.ts, glass-date-reel.tsx |
| `carousel` | GlassCarousel | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/carousel.json` | `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13` | dom-snapshot.ts, engine.ts, glass-button.tsx, glass-carousel.tsx, glass-layer.tsx |
| `sweep` | sweepPage | `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/sweep.json` | — | dom-snapshot.ts, engine.ts, glass-gather.ts, glass-sweep.ts, glass-wave-model.ts, glass-wave-renderer.ts |

`carousel` is **held back** upstream at this commit (`HELD` in `src/docs/content.ts`): `glass-carousel.tsx`, its demos and its registry entry exist in the repo, but the published registry and docs index leave it out (so the published `liquid-glass.json` whole-kit item does not include `glass-carousel.tsx`). To use it, copy `glass-carousel.tsx` by hand from the pinned commit; it needs the files of the `button` item (engine, dom-snapshot, glass-layer, glass-button) plus `@ui-sdk/react`.

## Other repo paths worth knowing (not copied into projects)

| Path | What |
| --- | --- |
| `README.md`, `LICENSE` (MIT), `AGENTS.md`, `CLAUDE.md` | Repo intro, licence, maintainers' rules |
| `skills/liquid-glass/SKILL.md`, `skills/liquid-glass/references/components.md`, `.../layout.md` | The upstream's own skill (installable with `npx skills add bilalgursen/liquid-glass`) |
| `components.json` | shadcn config of the docs site |
| `src/styles.css` | Docs-site CSS: Tailwind v4 `@theme` (fonts, type scale, easings), site colour tokens, light/dark (`[data-theme='dark']`) — **site chrome, not part of the kit** |
| `src/lib/utils.ts` | `cn` (from the `cn` package) taught the site's type scale |
| `src/docs/content.ts` | Source of every docs page, registry list (`REGISTRY`/`ITEMS`), `RELEASES` changelog |
| `src/docs/demos/*.tsx` | 56 demo files = the exact source of each live example (per-component list in `components.md`) |
| `src/lab/popup-motion/*` | Lab variants of popup motion (button-group, dropdown-menu, popover, popup, select, `tune.ts`) |
| `src/routes/{-$locale}/*-lab.tsx`, `tune.tsx` | Lab/tuning pages (card, carousel, cohesion, dialog, light, menu, mirror, popover, popup, pull, search, select, sweep, toast, wave) |
| `src/site/*` | Docs-site chrome (header, i18n `ui.ts`, theme, wave landing, sponsors…) — not part of the kit |
| `src/components/ui/*` | shadcn chrome controls (badge, button, native-select, navigation-menu, number-pop, sheet, table, tabs, toggle-group, toggle) for the **docs site only**, never for the kit |
| `scripts/ai-files.ts`, `scripts/verify-static-build.mjs` | Generators: `llms*.txt`, `public/docs/*.md`, `public/r/*.json`, skill references |
| `perf/**` | Performance harness (CDP frames, GPU, pixels, budgets) |
| `public/_headers`, `_redirects`, favicons | Site assets |
