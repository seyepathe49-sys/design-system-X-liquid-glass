<!-- Technical sheets generated from bilalgursen/liquid-glass @ eb79ea775ff7f099145a2731c4468dc756337fbf: exact exported TypeScript (verbatim from the source files), the upstream docs text, and the file closure of each registry item. -->

# Liquid Glass — component reference

Source of truth: `https://github.com/bilalgursen/liquid-glass` @ `eb79ea775ff7f099145a2731c4468dc756337fbf`. Everything below is copied or derived from that repo; nothing is invented. Full live-demo sources are in `docs-full.md`; engine, shader, tokens and CSS are in `engine-and-tokens.md`; file list with checksums in `file-manifest.md`.

Conventions:
- **Import path**: `@/components/liquid-glass` for what the barrel `index.ts` re-exports, otherwise the component's own file (e.g. `@/components/liquid-glass/glass-select`).
- All kit files use **relative** imports among themselves; copy the closure listed per component (or install the whole kit).
- Behaviour (keyboard, focus, forms, ARIA, positioning) comes from **UI SDK** (`@ui-sdk/core` + `@ui-sdk/react`, pinned `0.1.0-beta.13`); the engine draws only the glass.
- A "row" has one height (32/40/48 px). Glass is for controls, not for panels/sidebars/pages.
- The examples show **how to call** a component; their labels, data and links are placeholders.
- **Neutral-palette rule of this skill** (see SKILL.md): in a neutral project pass white/black/grey through the documented props (`color`, `tint`, `className` `bg-*`, `text-*`); never use the kit's default blue `#3291FF` or example colours.

## Index

| # | Verb | Export | Docs page | Registry item | Source file(s) |
| ---: | --- | --- | --- | --- | --- |
| 1 | Press | `GlassButton` | `/docs/button` | `button` | `glass-button.tsx` |
| 2 | Merge | `GlassActionButton` | `/docs/action-button` | `action-button` | `glass-action-button.tsx` |
| 3 | Travel | `GlassTabs` | `/docs/tabs` | `tabs` | `glass-tabs.tsx`, `glass-counter.tsx` |
| 4 | Flow | `GlassBadge` | `/docs/badge` | `badge` | `glass-badge.tsx` |
| 5 | Drag | `GlassSlideToConfirm` | `/docs/slide-to-confirm` | `slide-to-confirm` | `glass-slide-to-confirm.tsx` |
| 6 | Hold | `GlassCard` | `/docs/card` | `card` | `glass-card.tsx` |
| 7 | Slide | `RangeSlider` | `/docs/slider` | `slider` | `controls/RangeSlider.tsx` |
| 8 | Flip | `Switch` | `/docs/switch` | `switch` | `controls/Switch.tsx` |
| 9 | Tick | `Checkbox` | `/docs/checkbox` | `checkbox` | `controls/Checkbox.tsx` |
| 10 | Stretch | `GlassSelect` | `/docs/select` | `select` | `glass-select.tsx` |
| 11 | Share | `GlassButtonGroup` | `/docs/button-group` | `button-group` | `glass-button-group.tsx` |
| 12 | Open | `GlassDropdownMenu` | `/docs/dropdown-menu` | `dropdown-menu` | `glass-dropdown-menu.tsx` |
| 13 | Unfold | `GlassPopover` | `/docs/popover` | `popover` | `glass-popover.tsx` |
| 14 | Grow | `GlassMenu` | `/docs/menu` | `menu` | `glass-menu.tsx` |
| 15 | Find | `GlassSearch` | `/docs/search` | `search` | `glass-search.tsx` |
| 16 | Type | `GlassInput` | `/docs/input` | `input` | `glass-input.tsx` |
| 17 | Rise | `GlassDialog` | `/docs/dialog` | `dialog` | `glass-dialog.tsx` |
| 18 | Expand | `GlassAccordion` | `/docs/accordion` | `accordion` | `glass-accordion.tsx` |
| 19 | Arrive | `GlassToaster` | `/docs/toast` | `toast` | `glass-toast.tsx` |
| 20 | Spin | `GlassDateReel` | `/docs/date-reel` | `date-reel` | `glass-date-reel.tsx` |
| 21 | Browse | `GlassCarousel` | `/docs/carousel` | `carousel` (held back upstream) | `glass-carousel.tsx` |
| 22 | Turn | `sweepPage` | `/docs/sweep` | `sweep` | `glass-sweep.ts` |

---

## 1. GlassButton — Press

- **What**: Swells under the pointer, bends the page behind it.
- **Entry file**: `glass-button.tsx` (5187 B) — published
- **Import**: `import { GlassButton } from '@/components/liquid-glass'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/button.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-button.tsx`, `glass-layer.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (6): `glass-button-props`, `glass-button-tinted`, `glass-button-link`, `glass-button-scrim`, `glass-button-corners`, `glass-button-pull`
- **Docs**: https://liquidglass.onemorethink.dev/docs/button

### Exported TypeScript (verbatim from `glass-button.tsx`)

```ts
export type GlassButtonSize = 'sm' | 'md' | 'lg' | 'xl'

export type GlassButtonProps = {
  children?: ReactNode
  /** Glass look. Default `clear`. */
  material?: GlassMaterial
  size?: GlassButtonSize
  /** An icon element (e.g. a Hugeicons icon). */
  icon?: ReactNode
  iconPosition?: 'start' | 'end'
  /** Clear glass: how much tint covers the backdrop (0–1). */
  tint?: number
  /** Hold and drag: the button follows the pointer a little way, stretches along the pull and swings back when let go. Default `true`. */
  pull?: boolean
  /** Render the glass on the single child element (e.g. a router `<Link>`) instead of a `<button>`. */
  asChild?: boolean
  /** `quick`: a label or an icon that changes comes in over 250 ms instead of about 400 (Emil Kowalski's timings). Default: the page's tempo (`setGlassTempo`), else `default`. */
  tempo?: GlassTempo
  className?: string
} & Omit<ComponentProps<typeof Button>, 'children' | 'className' | 'render'>

export function GlassButton({
  children,
  material = 'clear',
  size = 'md',
  icon,
  iconPosition = 'end',
  tint,
  pull = true,
  asChild = false,
  tempo,
  className = '',
  type = 'button',
  ...rest
}: GlassButtonProps)

export default GlassButton
```

### Upstream docs text

> A button made of glass. Clear glass bends the page behind it; tinted glass takes your background colour.

> Demo: `src/docs/demos/glass-button-clear.tsx` (full source in `docs-full.md`)

**Use it for**

- One action: a call to action, a toolbar button, a link that looks like a button.
- Clear glass over imagery or colour, where the bend shows.

**Not for**

- An async action whose result should show on the button: use GlassActionButton.
- Choosing between options: use GlassTabs.
- Every button of a dense form: keep the glass for the action that matters.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/button.json
```

> The button underneath is UI SDK's, so Button needs `@ui-sdk/core` and `@ui-sdk/react`. Return a Promise from `onClick` and the button stays pending until it settles: it ignores further presses and says so to screen readers. The install command adds both packages at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import { GlassButton } from '@/components/liquid-glass'

<GlassButton>Get started</GlassButton>
<GlassButton material="tinted" className="bg-sky-500 text-white">Save</GlassButton>
<GlassButton asChild>
  <Link href="/docs">Read the docs</Link>
</GlassButton>
```

#### Examples

#### Every prop, side by side

> Demo: `src/docs/demos/glass-button-props.tsx` (full source in `docs-full.md`)

One row per prop, its values next to each other: `material` (clear glass and three colours of tinted glass), `tint` in five steps from 0 to 1 over flat colour, the four of `size`, `icon` with `iconPosition`, and `pull`. The buttons of a row sit 10 px apart: hold one and pull it towards its neighbour, and the two melt into one body.

#### Tinted colours and sizes

> Demo: `src/docs/demos/glass-button-tinted.tsx` (full source in `docs-full.md`)

Colour tinted glass with a normal class such as `bg-sky-500`; the glass paints itself in that colour and adds light and shadow. A `border-*` class becomes the glass rim.

#### As a link (asChild)

> Demo: `src/docs/demos/glass-button-link.tsx` (full source in `docs-full.md`)

With `asChild` the glass goes on your single child element instead of a `<button>`: an `<a>`, a Next.js `<Link>`, a TanStack Router `<Link>`. Your element keeps its own props and navigation.

#### Over colour with a scrim

> Demo: `src/docs/demos/glass-button-scrim.tsx` (full source in `docs-full.md`)

Clear glass repaints what lies behind it: background colours, gradients and images, `<img>` and `<video>` the way the page crops them (`object-fit`), text, inline SVG icons and backdrop blur, in their stacking order. Shadows, `::before`/`::after` and conic gradients are not painted.

> An image from another origin must be served with CORS headers (image CDNs usually send them): the glass requests it again with CORS, and leaves it out if the server refuses.

#### Square corners

> Demo: `src/docs/demos/glass-button-corners.tsx` (full source in `docs-full.md`)

The glass takes the corners of the element it sits on. Add a `rounded-*` class and the lens, its rim and its shadow follow; the bend stays as deep as on a pill.

#### Hold and drag (pull)

> Demo: `src/docs/demos/glass-button-pull.tsx` (full source in `docs-full.md`)

A pointer that holds the button and drags away pulls it after itself. The button follows a little way through a rubber band (10 px at most on a wide button), stretches along the pull and thins across it, and swings back like gel when you let go. A button up to 72 px follows from the point it was pressed at; a wider one moves only once the pointer is past its edge. On by default (`pull={false}` keeps the button in its place), and still under reduced motion. Let go outside the button and nothing is clicked, as with any button.

Two buttons that come near each other melt into one body, as two drops of liquid do: pull the round button towards the wide one above. Within reach the sides that face each other lean out, nearer still a bridge forms, and it thins and lets go as they part. They begin to melt once the gap between them is under 6 px, and join under half of that (`COHESION` in `engine.ts`). Joined, hold one and part of its light runs on into the other. Every button of the kit does it, Action Button and Button Group included; a card, a menu or a lens never melts.

> Speed: the kit has two, Default and Quick. Quick plays Emil Kowalski's timings; the default is the speed the glass was made with. Set it on one component with `tempo`, or for the whole page once with `setGlassTempo('quick')`; the prop wins over the page. Nothing extra to install.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `tempo` | `'default' \| 'quick'` | `'default'` | On `GlassButton`: `quick`: the label changes in 250 ms instead of about 400 (Emil Kowalski's timings). Left out: the page's tempo (`setGlassTempo`), else `default`, the speed it was made with. |
| `material` | `'clear' \| 'tinted'` | `'clear'` | Clear bends the page; tinted uses the background colour. |
| `size` | `'sm' \| 'md' \| 'lg' \| 'xl'` | `'md'` | Height 32, 40, 48 or 64 px. |
| `icon` | `ReactNode` | — | An icon element (e.g. a Hugeicons icon). |
| `iconPosition` | `'start' \| 'end'` | `'end'` | Which side the icon sits on. |
| `tint` | `number` | `0.6` | Clear glass only: how much tint covers the backdrop (0–1). |
| `asChild` | `boolean` | `false` | Put the glass on the single child element instead of a `<button>`. |
| `pull` | `boolean` | `true` | Hold and drag: the button follows the pointer a little way, stretches along the pull and swings back when let go. |
| `…rest` | `button attributes` | — | Passed to the button: `onClick`, `disabled`, `type`, and UI SDK's `pendingAnnouncement` and `focusableWhenDisabled`. |

#### Accessibility

- A real `<button>` (or your own element with `asChild`): focus, Enter and Space work as usual.
- The glass canvas is `aria-hidden`; only your label is announced.
- Icon-only buttons need an `aria-label`.

Source: https://liquidglass.onemorethink.dev/docs/button

---

## 2. GlassActionButton — Merge

- **What**: The arrow is a droplet: press it and it melts in for good.
- **Entry file**: `glass-action-button.tsx` (17141 B) — published
- **Import**: `import { GlassActionButton } from '@/components/liquid-glass'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/action-button.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-action-button.tsx`, `glass-gather.ts`, `glass-layer.tsx`, `glass-sweep.ts`, `glass-wave-model.ts`, `glass-wave-renderer.ts`
- **npm packages**: none
- **Demos** (1): `glass-action-button-reset`
- **Docs**: https://liquidglass.onemorethink.dev/docs/action-button

### Exported TypeScript (verbatim from `glass-action-button.tsx`)

```ts
export type GlassActionState = 'idle' | 'pending' | 'success'

/** The page's turn on a success: `sweepPage`'s own options, with the action as its work. */
export type GlassActionSweep = {
  /**
   * Turns the page as the band leaves: a navigation, or a state update (flushed for you). It runs
   * inside a view transition, so the new page has to be there when it returns or resolves.
   * Left out, the band crosses the page as it is, and the button's success is what has changed.
   */
  change?: () => unknown
  /** Where the band comes from: a side of the screen, or `center`, a ring out of the button. Default: `SWEEP.from`. */
  from?: SweepFrom
  /** Four colours of your own (hex), from the back of the band's wake to its front; `null` is the kit's palette. Default: `SWEEP.colors`. */
  colors?: readonly string[] | null
  /** Numbers of `SWEEP` for this button's turn alone (a palette of its own, say), as `sweepPage` takes them. `from` and `colors` win over it. */
  tune?: Partial<typeof SWEEP>
}

export type GlassActionButtonProps = {
  /** The idle label; also the button's accessible name. */
  children: ReactNode
  /** Runs on press. Return a promise to stay pending until it settles. */
  onAction: () => unknown
  /** Called when `onAction` throws or rejects; the button returns to idle. */
  onActionError?: (error: unknown) => void
  /** Label while `onAction` runs. Default: the idle label. */
  pendingLabel?: ReactNode
  /** Label after `onAction` succeeds. Default: the idle label. */
  successLabel?: ReactNode
  /** Replaces the idle label after a failure, until the next press: say what went wrong and that a press tries again. Default: the idle label. */
  errorLabel?: ReactNode
  /** Milliseconds after a success before the droplet splits off again. 0 (default) stays merged. */
  resetAfter?: number
  /** Change it to return to idle: the droplet splits off again, and a running action's result is dropped. */
  resetKey?: unknown
  /** The droplet's idle icon. Default: an arrow. */
  icon?: ReactNode
  /**
   * Turn the page on a success: the page leans in towards the button while the action runs (a
   * second and a half at the least, `SWEEP.gather`), then a band of colour crosses the screen and
   * the success lands behind it, with whatever `change` did to the page. `true` is the band alone.
   * Where no sweep can play (reduced motion, no WebGL, no view transitions) the button behaves as
   * it does without it, and `change` is still called. One per app, not one per button.
   */
  sweep?: boolean | GlassActionSweep
  material?: GlassMaterial
  size?: 'sm' | 'md' | 'lg'
  /** Clear glass: how much tint covers the backdrop (0–1). */
  tint?: number
  className?: string
} & Omit<ButtonHTMLAttributes<HTMLButtonElement>, 'children' | 'className' | 'onClick'>

export function GlassActionButton({
  children,
  onAction,
  onActionError,
  pendingLabel,
  successLabel,
  errorLabel,
  resetAfter = 0,
  resetKey,
  icon,
  sweep = false,
  material = 'clear',
  size = 'md',
  tint,
  disabled = false,
  className = '',
  type = 'button',
  ...rest
}: GlassActionButtonProps)

export default GlassActionButton
```

### Upstream docs text

> A button for one async action. Its arrow floats apart as a glass droplet; press it and the droplet melts into the body, and stays.

> Demo: `src/docs/demos/glass-action-button-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- One async commit whose result belongs on the button: Deploy, Publish, Add to cart, Subscribe.
- Actions that stay done: the merged "Deployed ✓" is the new state of the page.

**Not for**

- Plain links and instant actions: use GlassButton.
- Toggling back and forth between two states: use GlassTabs.
- More than one per screen: the droplet is the kit's one gooey effect, keep it special.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/action-button.json
```

#### Usage

```tsx
import { GlassActionButton } from '@/components/liquid-glass'

<GlassActionButton
  material="tinted"
  className="bg-neutral-900 text-white"
  pendingLabel="Deploying"
  successLabel="Deployed"
  onAction={deploy} // return the promise
>
  Deploy
</GlassActionButton>
```

#### The flow

- **Idle.** The arrow floats apart from the body as a separate glass droplet.
- **Press.** The droplet stretches back on a gooey bridge and melts into the body.
- **Pending.** One body; the label morphs to `pendingLabel` and a spinner turns where the arrow was, until the promise from `onAction` settles.
- **Success.** Still one body: `successLabel` and a check that draws itself in. As it lands the glass swells, as if hovered and pressed at the same time, lights up from its middle as a press lights it, and stretches the label and the check with it; it lets go a moment after the label is in. It stays merged, unless you set `resetAfter`.
- **Error.** If `onAction` throws, the droplet splits off again, `errorLabel` takes the label's place until the next press and `onActionError` gets the error.
- **Start over.** Change `resetKey` and the droplet splits off again from any state. Don't remount the button with `key`: that snaps it back.

#### Examples

#### Reset after success, and a failing action

> Demo: `src/docs/demos/glass-action-button-reset.tsx` (full source in `docs-full.md`)

With `resetAfter={2400}` the droplet splits off again 2.4 seconds after a success, ready for the next press. Any icon element can be the droplet with `icon`; the spinner and the check are built in.

#### An action that turns the page

Some actions change everything on the screen: Publish, Pay, Sign in. Give that one button `sweep`. The button shows its `pendingLabel` and its spinner for as long as the action runs; when the action succeeds the page is drawn a little towards where the wave will leave from (the top of the screen, unless `from` says otherwise), a wave of colour crosses the screen, and behind it the success has landed and the page is the next one. The button at the top of this page has it, as a ring opening from under the button (`from: 'center'`) in four blues of its own (`colors`): press Deploy.

```tsx
<GlassActionButton
  pendingLabel="Publishing"
  successLabel="Published"
  onAction={publish}                                   // what the page waits on
  sweep={{
    change: () => router.push('/published'),           // what turns the page
    from: 'top',                                       // or bottom, left, right, center
    colors: ['#cb30e0', '#ff2d55', '#ff8d28', '#ffcc00'],
  }}
>
  Publish
</GlassActionButton>
```

This is Sweep (`sweepPage` of `glass-sweep.ts`), called from the button: `onAction` is the work the page waits on, and `sweep.change` is what turns the page, a navigation or a state update (flushed for you). `from` and `colors` are Sweep's own, and default to `SWEEP`'s; `sweep` alone, with no `change`, sends the band across the page as it is. The page is given a second and a half to lean in however soon the action is done, so keep `sweep` for an action worth that wait. An action that fails lets the page go without turning it. Where no sweep can play (reduced motion, no WebGL, no view transitions) the button behaves as it does without `sweep`, and `change` is still called. It is the same motion as glimm's Publish demo (glimm.dev, MIT), from which Sweep is ported.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | — | The idle label, and the button's accessible name. |
| `onAction` | `() => unknown` | — | Required. Runs on press; return a promise to stay pending until it settles. |
| `onActionError` | `(error) => void` | — | Called when `onAction` throws; the button returns to idle. |
| `pendingLabel` | `ReactNode` | `children` | Label while `onAction` runs. |
| `successLabel` | `ReactNode` | `children` | Label after it succeeds. |
| `errorLabel` | `ReactNode` | `children` | Replaces the idle label after a failure, until the next press. Say what went wrong and that a press tries again. |
| `resetAfter` | `number` | `0` | Milliseconds before splitting off again after a success. `0` stays merged. |
| `resetKey` | `unknown` | — | Change it to return to idle: the droplet splits off again. A running action's result is dropped. |
| `icon` | `ReactNode` | `arrow` | The droplet's idle icon. |
| `sweep` | `boolean \| { change?: () => unknown; from?: SweepFrom; colors?: string[] \| null; tune?: Partial<typeof SWEEP> }` | `false` | Turns the page on a success: when the action is done the page is drawn a little towards where the wave will leave from, then a wave of colour crosses the screen with the success, and what `change` did, behind it. `from`, `colors` and `tune` (numbers of `SWEEP` for this turn alone) as on Sweep. |
| `material` | `'clear' \| 'tinted'` | `'clear'` | As on GlassButton. |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Height 32, 40 or 48 px. |
| `…rest` | `button attributes` | — | Passed to the `<button>` (not `onClick`: use `onAction`). |

#### Accessibility

- A real `<button>`; Enter and Space run the action.
- Pending sets `aria-busy`, and pending or done sets `aria-disabled` instead of `disabled`, so focus stays on the button.
- A `role="status"` region announces the pending and success labels.
- With reduced motion the droplet and labels switch without animation, and `sweep` plays nothing: the page just turns.

Source: https://liquidglass.onemorethink.dev/docs/action-button

---

## 3. GlassTabs — Travel

- **What**: The selection travels as a lens that magnifies what it passes.
- **Entry file**: `glass-tabs.tsx` (4155 B) — published
- **Import**: `import { GlassTabs } from '@/components/liquid-glass'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/tabs.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-counter.tsx`, `glass-layer.tsx`, `glass-lens.tsx`, `glass-tabs.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (2): `glass-tabs-icons`, `glass-tabs-vertical`
- **Docs**: https://liquidglass.onemorethink.dev/docs/tabs

### Exported TypeScript (verbatim from `glass-tabs.tsx`)

```ts
export type GlassTabOption<T extends string> = { value: T; label: ReactNode; icon?: ReactNode; 'aria-label'?: string }

export type GlassTabsProps<T extends string> = {
  options: readonly GlassTabOption<T>[]
  value: T | null
  onValueChange: (value: T) => void
  'aria-label': string
  /** Side by side (default) or stacked. */
  orientation?: 'horizontal' | 'vertical'
  /** Submits the selected value under this name with the form around it. */
  name?: string
  size?: 'sm' | 'md' | 'lg'
  /** Classes of the selected (resting) pill; its background colour is the lens colour. */
  highlightClassName?: string
  className?: string
}

export function GlassTabs<T extends string>({
  options,
  value,
  onValueChange,
  orientation = 'horizontal',
  name,
  size = 'md',
  highlightClassName = 'bg-white dark:bg-neutral-700',
  className = '',
  ...aria
}: GlassTabsProps<T>)

export default GlassTabs
```

### Upstream docs text

> A segmented control whose selection travels as a glass lens.

> Demo: `src/docs/demos/glass-tabs-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- Switching a view or a range in place: Day / Week / Month, List / Grid.
- Two to five short options.

**Not for**

- Navigating between pages: use links.
- Long lists of options: use a select.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/tabs.json
```

> The behaviour (one tab stop, arrow keys, a hidden radio per option for forms) comes from UI SDK's segmented control, so Tabs needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import { GlassTabs } from '@/components/liquid-glass'

const [view, setView] = useState('week')

<GlassTabs
  aria-label="Range"
  value={view}
  onValueChange={setView}
  options={[
    { value: 'day', label: 'Day' },
    { value: 'week', label: 'Week' },
  ]}
/>
```

#### Examples

#### With icons

> Demo: `src/docs/demos/glass-tabs-icons.tsx` (full source in `docs-full.md`)

#### Vertical

> Demo: `src/docs/demos/glass-tabs-vertical.tsx` (full source in `docs-full.md`)

`orientation="vertical"` stacks the segments and turns the lens to drag up and down (`ArrowUp` / `ArrowDown` move between them). `GlassLens` also follows `aria-orientation="vertical"` or a vertical column of options on its own.

When the selection changes, the highlight leaves its option, becomes clear glass that bends the labels it passes, and settles as a flat pill again. Press and hold, and the glass opens where the press lands: on the selected option the lens opens in place; on another, glass grows out of the press while the highlight fades, and settles there when you let go. Drag it and release to choose.

#### Your own markup

Already have tabs (Radix Tabs, your own radio group)? Put the lens on them with `GlassLens`, which ships with GlassTabs:

- The container is `relative isolate` and `<GlassLens value={value} />` is its first child.
- Options carry `role="radio"` or `role="tab"` (Radix Tabs works as is)
- The selected option contains the resting highlight, marked `data-glass-highlight`. Its background colour is the lens colour and its corners are the lens corners: `rounded-full` travels as a pill, `rounded-lg` as a rounded rectangle.
- Hide the highlight while the lens moves: `[[data-glass-moving]_&]:opacity-0`.
- Under the lens a label reads in the selected colour, cut to the shape of the glass; give the selected label its unselected colour while the lens is away from it with `[[data-glass-traveling]_&]:…`, and leave colour transitions off the labels.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `options` | `{ value, label, icon?, aria-label? }[]` | — | The segments. |
| `value` | `string \| null` | — | Selected value (controlled). |
| `onValueChange` | `(value) => void` | — | Called with the new value. |
| `aria-label` | `string` | — | Required: names the group for screen readers. |
| `name` | `string` | — | Submits the selected value under this name with the form around it. |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Segment height 28, 32 or 40 px. |
| `orientation` | `'horizontal' \| 'vertical'` | `'horizontal'` | Side by side or stacked. |
| `highlightClassName` | `string` | `'bg-white dark:bg-neutral-700'` | Classes of the resting pill; its background is the lens colour. |
| `GlassLens value` | `string \| number \| null` | — | Your own markup: the selected value; any change moves the lens. |
| `GlassLens orientation` | `'horizontal' \| 'vertical'` | — | Drag axis. Omit to follow `aria-orientation` or the options' layout. |
| `GlassLens disabled` | `boolean` | `false` | No lens; the highlight simply jumps. |

#### Accessibility

- Radiogroup pattern: one tab stop, arrow keys move the selection.
- Icon-only options take an `aria-label` each.
- With reduced motion the pill simply jumps.

Source: https://liquidglass.onemorethink.dev/docs/tabs

---

## 4. GlassBadge — Flow

- **What**: Text flows through the glass; the rim bends each letter.
- **Entry file**: `glass-badge.tsx` (9963 B) — published
- **Import**: `import { GlassBadge } from '@/components/liquid-glass'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/badge.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-badge.tsx`, `glass-layer.tsx`
- **npm packages**: none
- **Demos** (6): `glass-badge-colors`, `glass-badge-palette`, `glass-badge-product`, `glass-badge-dock`, `glass-badge-tint`, `glass-badge-inline`
- **Docs**: https://liquidglass.onemorethink.dev/docs/badge

### Exported TypeScript (verbatim from `glass-badge.tsx`)

```ts
export type GlassBadgeProps = {
  children: string
  /** Separator colour (CSS). Default: the text colour. */
  dotColor?: string
  /** Loops per second at rest. */
  speed?: number
  /** Opacity of the tint over the backdrop (0–1). */
  tint?: number
  className?: string
}

export function GlassBadge({ children, dotColor, speed = 0.4, tint = 0.82, className = '' }: GlassBadgeProps)

export default GlassBadge
```

### Upstream docs text

> A small glass badge with its text flowing through the lens.

> Demo: `src/docs/demos/glass-badge-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- One short word on a card or a tab: New, Beta, Live.

**Not for**

- Counts or status that must be read at a glance: the text is moving.
- Several on one screen: the motion competes.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/badge.json
```

#### Usage

```tsx
import { GlassBadge } from '@/components/liquid-glass'

<div className="relative">
  <Card />
  <GlassBadge className="absolute -top-2 -right-2">New</GlassBadge>
</div>
```

#### Behaviour

The text is drawn beneath the glass, so the rim bends the letters as they pass. Whatever sits behind the badge shows through, softly blurred. Hovering the badge's positioned parent speeds the flow up. Colour it with `bg-*` and `text-*`. With `tint` at 0.6 or below the glass counts as clear, and its rim mirrors the colours around it.

#### Examples

#### Your colours

> Demo: `src/docs/demos/glass-badge-colors.tsx` (full source in `docs-full.md`)

The badge takes its colour from its own classes: `bg-*` is the glass, `text-*` the text that flows through it, and `dotColor` the square between repeats. Hover speeds up only the badge whose positioned parent is under the pointer.

#### A palette

> Demo: `src/docs/demos/glass-badge-palette.tsx` (full source in `docs-full.md`)

Any `bg-*` works as the glass. Pair it with a `text-*` that reads on it (dark text on amber, white on the rest) and a `dotColor` a shade away from the text. They sit side by side here only to compare: in a product, keep to one badge per view.

#### On a product, for a sale

> Demo: `src/docs/demos/glass-badge-product.tsx` (full source in `docs-full.md`)

A rose badge hangs off the corner of the cover. Half of it is over the yellow and half over the page, so the glass shows both.

#### On a dock item

> Demo: `src/docs/demos/glass-badge-dock.tsx` (full source in `docs-full.md`)

Put the badge inside the button and give the button `relative`: the orange badge then speeds up when that item is hovered, not the whole dock.

#### Clearer glass over colour

> Demo: `src/docs/demos/glass-badge-tint.tsx` (full source in `docs-full.md`)

`tint` is how much of the badge colour covers what is behind it. At the default `0.82` the badge reads as a solid colour; lower it over a colourful backdrop and the backdrop shows in the glass, softly blurred. `speed` is the pace at rest, in loops per second. The badge is 64 px wide by default: widen it with a `w-*` class for a longer word.

#### Inline, next to a label

> Demo: `src/docs/demos/glass-badge-inline.tsx` (full source in `docs-full.md`)

Without a position class the badge sits in the line like any inline element. Give the row `relative` so the hover that speeds the text up belongs to that row.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `string` | — | The text: one short word. |
| `dotColor` | `string` | `currentColor` | Separator colour between repeats. |
| `speed` | `number` | `0.4` | Loops per second at rest. |
| `tint` | `number` | `0.82` | Opacity of the badge colour over the backdrop. |
| `className` | `string` | — | Position and colour (`bg-*`, `text-*`). |

#### Accessibility

- The text is announced once, not as a loop.
- With reduced motion the text stands still, centred.

Source: https://liquidglass.onemorethink.dev/docs/badge

---

## 5. GlassSlideToConfirm — Drag

- **What**: Drag the glass thumb to the end to confirm.
- **Entry file**: `glass-slide-to-confirm.tsx` (52847 B) — published
- **Import**: `import { GlassSlideToConfirm } from '@/components/liquid-glass'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/slide-to-confirm.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-layer.tsx`, `glass-slide-to-confirm.tsx`
- **npm packages**: none
- **Demos** (1): `glass-slide-to-confirm-compact`
- **Docs**: https://liquidglass.onemorethink.dev/docs/slide-to-confirm

### Exported TypeScript (verbatim from `glass-slide-to-confirm.tsx`)

```ts
export type GlassSlideState = 'idle' | 'pending' | 'success'

export type GlassSlideSize = 'sm' | 'md' | 'lg' | 'xl'

export type GlassSlideToConfirmProps = {
  /** The instruction, written in the track and used as the slider's name: "Slide to send $240". */
  children: string
  /** Runs once the thumb reaches the end. Return a promise to stay pending until it settles. */
  onConfirm: () => unknown
  /** Called when `onConfirm` throws or rejects; the thumb springs back to the start. */
  onConfirmError?: (error: unknown) => void
  /** Written beside the spinner while `onConfirm` runs. */
  pendingLabel?: string
  /** Written beside the check once it succeeds. */
  successLabel?: string
  /** Replaces the instruction after a failure, until the next slide. */
  errorLabel?: string
  /** Share of the track the thumb must pass before letting go confirms. The end itself confirms without letting go. */
  threshold?: number
  /** Milliseconds after a success before the track opens again. `0` stays confirmed. */
  resetAfter?: number
  /** Nudge the thumb every few seconds until it has been touched, to show that it moves. */
  hint?: boolean
  /** The label is dim and a band of light crosses it again and again, at rest and while the thumb is dragged over it. `false` leaves the label plain. */
  shimmer?: boolean
  /** The thumb's idle icon (default: a chevron). */
  icon?: ReactNode
  size?: GlassSlideSize
  /** Classes of the fill the thumb pulls behind it: its `bg-*` and the `text-*` written on it. */
  fillClassName?: string
  /** `false` leaves the track bare: the thumb pulls no fill behind it, and `fillClassName` colours the success alone. */
  fill?: boolean
  /** The held thumb's rim mirrors the page around the track: a colourful neighbour lights the rim that faces it, and the icon glows. */
  mirror?: boolean
  disabled?: boolean
  className?: string
}

export function GlassSlideToConfirm({
  children,
  onConfirm,
  onConfirmError,
  pendingLabel,
  successLabel,
  errorLabel,
  threshold = 0.9,
  resetAfter = 0,
  hint = true,
  shimmer = true,
  icon,
  size = 'md',
  fillClassName = 'bg-[#3291FF] text-white',
  fill = true,
  mirror = false,
  disabled = false,
  className = '',
}: GlassSlideToConfirmProps)

export default GlassSlideToConfirm
```

### Upstream docs text

> A slide-to-confirm track. Drag its glass thumb to the end to run one deliberate action; let go early and it springs back.

> Demo: `src/docs/demos/glass-slide-to-confirm-mirror.tsx` (full source in `docs-full.md`)

**Use it for**

- A routine action a stray tap must not trigger: send money, pay, unlock, start a shift.
- Phone-first surfaces, where a deliberate horizontal gesture replaces a confirm dialog.

**Not for**

- Easily undone actions: use GlassButton.
- An async action a single press may start: use GlassActionButton.
- Consequences people must read first: use a dialog.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/slide-to-confirm.json
```

#### Usage

```tsx
import { GlassSlideToConfirm } from '@/components/liquid-glass'

<GlassSlideToConfirm
  pendingLabel="Sending"
  successLabel="Sent"
  errorLabel="Not sent, slide to retry"
  onConfirm={send} // return the promise
>
  Slide to send $240
</GlassSlideToConfirm>
```

#### The flow

- **Idle.** The thumb rests at the start as frosted white glass; the instruction is written in the track, dim, and a band of light keeps crossing it (`shimmer`).
- **Drag.** The thumb turns to clear glass and bends the fill and the label it passes; its chevron stays in place, in the fill's text colour. It stays round while held, and speed stretches it along its travel. The fill trails a moment behind, joined to the thumb by a bridge that thins as they pull apart, and the track and the fill swell around the thumb like a membrane. Pushed against the start the wall gives a little, and the thumb stays round there.
- **Let go early.** Below `threshold` the thumb springs back; the fill's tail follows and is absorbed after it.
- **The end.** A thumb carried to the end confirms there, without waiting for the finger to lift.
- **Pending.** Past the threshold the thumb lands at the end, the track draws in to a ring around it and `pendingLabel` appears beside it while a spinner takes the chevron's place, until the promise from `onConfirm` settles.
- **Success.** The white glass takes the fill's colour and the chevron's stroke bends into a check, beside `successLabel`; the thumb swells and settles as the check appears. It stays confirmed, unless you set `resetAfter`: then the track opens first, `successLabel` leaving with its edge, and the thumb flies home after it, squashing a little as it lands against the start.
- **Error.** If `onConfirm` throws, the track opens again, the thumb returns and `errorLabel` replaces the instruction until the next slide.

#### Examples

#### A fill, and an action that takes a moment

> Demo: `src/docs/demos/glass-slide-to-confirm-compact.tsx` (full source in `docs-full.md`)

`fill={false}` leaves the track bare: the thumb pulls no fill behind it and bends the label alone, its icon dark on a light page and white on a dark one; `fillClassName` then colours only the success. `mirror` lets the held thumb's rim mirror the page around the track, so a colourful neighbour (the orange button in the preview at the top of this page) lights the rim that faces it, and the icon inside glows. Both are off unless you ask: the thumb mirrors only while it is clear, never at rest.

Colour the fill with `fillClassName`: its `bg-*` is the fill, its `text-*` is the label written on it, and the thumb's icon while the glass is clear. At rest the thumb is always frosted white glass with a dark icon (a flat white disc without WebGL2). The control fills its container, so set the width on a parent or with `className`.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `string` | — | The instruction in the track, and the slider's accessible name. |
| `onConfirm` | `() => unknown` | — | Required. Runs once the thumb reaches the end; return a promise to stay pending until it settles. |
| `onConfirmError` | `(error) => void` | — | Called when `onConfirm` throws; the thumb springs back. |
| `pendingLabel` | `string` | — | Written beside the spinner while `onConfirm` runs. |
| `successLabel` | `string` | — | Written beside the check after it succeeds. |
| `errorLabel` | `string` | — | Replaces the instruction after a failure, until the next slide. |
| `threshold` | `number` | `0.9` | Share of the track the thumb must pass before letting go confirms. The end itself confirms without letting go. |
| `resetAfter` | `number` | `0` | Milliseconds after a success before the track opens again. `0` stays confirmed. |
| `hint` | `boolean` | `true` | Nudges the thumb every few seconds until it has been touched. Off with reduced motion. |
| `shimmer` | `boolean` | `true` | The label is dim and a band of light crosses it, at rest and while the thumb is dragged. `false` leaves the label plain. Off with reduced motion. |
| `icon` | `ReactNode` | `chevron` | The thumb's idle icon. |
| `size` | `'sm' \| 'md' \| 'lg' \| 'xl'` | `'md'` | Track height 40, 48, 56 or 96 px. |
| `fillClassName` | `string` | `'bg-[#3291FF] text-white'` | Classes of the fill: its colour and the colour of the text on it. |
| `fill` | `boolean` | `true` | `false` leaves the track bare: no fill behind the thumb; `fillClassName` colours the success alone. |
| `mirror` | `boolean` | `false` | The held thumb's rim mirrors the page around the track: a colourful neighbour lights the rim that faces it, and the icon glows. |
| `disabled` | `boolean` | `false` | Dims the control and ignores pointer and keyboard. |
| `className` | `string` | — | Width and position of the track. |

#### Accessibility

- A real `role="slider"` named by its label, with `aria-valuenow` kept in step with the thumb.
- Arrow keys move the thumb in tenths, Page Up and Page Down in quarters, Home returns it and End confirms. Holding Space or Enter glides it to the end; letting go early springs it back.
- A `role="status"` region announces the pending, success and error labels. While pending or confirmed the slider is `aria-disabled`.
- Success is never colour alone: the chevron becomes a check and the label is written beside it.
- Vertical page scroll still works over the control on touch. With reduced motion each state shows at once.

Source: https://liquidglass.onemorethink.dev/docs/slide-to-confirm

---

## 6. GlassCard — Hold

- **What**: Holds your content; its rim bends what slides behind.
- **Entry file**: `glass-card.tsx` (6273 B) — published
- **Import**: `import { GlassCard } from '@/components/liquid-glass'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/card.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-card.tsx`, `glass-layer.tsx`
- **npm packages**: none
- **Demos** (1): `glass-card-widgets`
- **Docs**: https://liquidglass.onemorethink.dev/docs/card

### Exported TypeScript (verbatim from `glass-card.tsx`)

```ts
export type GlassCardProps = {
  children?: ReactNode
  /** Glass look. Default `clear`: frosts and bends what is behind. `tinted` takes the card's own background colour. */
  material?: GlassMaterial
  /** Clear glass: how much tint covers the backdrop (0–1). Default: 0.85 of white on a light page, 0.62 of a dark grey on a dark one; yours applies to both. */
  tint?: number
  /** Clear glass: how much the backdrop is frosted, in px like CSS `blur()` (default 3). `0` shows it sharp. */
  blur?: number
  /** Repaint the backdrop every frame, for content that moves behind the card. It then draws while on screen. */
  live?: boolean
  /** Fine-tuning of the glass: tint colour, a rim line, frost mix, bend, light and shadow. Merged over the card's own. */
  optics?: GlassOptics
  className?: string
} & Omit<HTMLAttributes<HTMLDivElement>, 'children' | 'className'>

export function GlassCard({ children, material = 'clear', tint, blur = BLUR, live = false, optics, className = '', style, ...rest }: GlassCardProps)

export default GlassCard
```

### Upstream docs text

> A card made of frosted glass. Your content sits on it; its face blurs and tints whatever lies behind so the text stays readable, and its rim pulls it towards the centre.

> Demo: `src/docs/demos/glass-card-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- A small surface of content over colour, imagery or motion: a widget, a now-playing card, a summary.
- One or two cards, where what is behind them is part of the design.

**Not for**

- Long text and forms: the backdrop shows through. Use a plain card.
- A card on a flat background: there is nothing to bend.
- One clickable action: use GlassButton.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/card.json
```

#### Usage

```tsx
import { GlassCard } from '@/components/liquid-glass'

<GlassCard className="w-64 p-5">
  <p className="font-semibold">Wednesday</p>
  <p className="text-sm opacity-60">Design review · 10:00</p>
</GlassCard>

// Something moves behind it: repaint what it bends every frame.
<GlassCard live className="size-44 p-4">…</GlassCard>

// Clearer glass: no frost, less tint.
<GlassCard blur={0} tint={0.3} className="w-64 p-5">…</GlassCard>
```

#### Examples

#### Widgets over a wallpaper

> Demo: `src/docs/demos/glass-card-widgets.tsx` (full source in `docs-full.md`)

Over a still backdrop, like the wallpaper here, the card needs no `live`. Like every glass in the kit it repaints only when something changes, and draws nothing at rest. Turn `live` on only when content moves behind the card, as with the rows of colour above: the card then draws every frame while it is on screen.

The rim pulls what is behind towards the card's centre, by 6.5% of the viewport, fading fast, close to the edge, so type and colour stretch along it. The face then frosts the bent picture with a 3 px blur (`blur`), makes its colours 1.5 times as vivid and covers it with a tint (`tint`): 85% white on a light page, 62% of a dark grey on a dark one. Light glass draws no line at its edge; dark glass carries a white hairline along its rim. There is no colour split or light, only a soft drop shadow. Unlike a button, the card stays still under the pointer: it holds content, it does not swell. Size and padding come from your classes, and the glass takes the card's corners: `rounded-[28px]` by default, any `rounded-*` class to change them. Text on clear glass follows the tone the glass ends up (`data-glass-tone`), so it reads on light and dark backdrops. For a coloured card, use `material="tinted"` with a `bg-*` class.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | — | The card's content. |
| `material` | `'clear' \| 'tinted'` | `'clear'` | Clear bends what is behind; tinted uses the background colour. |
| `tint` | `number` | `0.85 / 0.62` | Clear glass only: how much tint covers the backdrop (0–1): white on a light page (0.85), a dark grey on a dark one (0.62). Yours applies to both. |
| `blur` | `number` | `3` | Clear glass only: how much the backdrop is frosted, in px like CSS `blur()`. `0` shows it sharp. |
| `live` | `boolean` | `false` | Repaint the backdrop every frame, for content that moves behind the card. |
| `className` | `string` | — | Size, padding, corners (`rounded-*`) and, for tinted glass, colour (`bg-*`). |
| `…rest` | `div attributes` | — | Passed to the `<div>` (`role`, `aria-label`, `onClick`…). |

#### Accessibility

- A plain `<div>`: when the card stands for one thing, name it (`role="group"` with an `aria-label`).
- The glass canvas is `aria-hidden`; only your content is read.
- Content that moves behind it should respect reduced motion: the rows above stop.

Source: https://liquidglass.onemorethink.dev/docs/card

---

## 7. RangeSlider — Slide

- **What**: The thumb opens into a wide lens that bends the track and stretches as it moves.
- **Entry file**: `controls/RangeSlider.tsx` (9447 B) — published
- **Import**: `import { RangeSlider } from '@/components/liquid-glass/controls/RangeSlider'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/slider.json`
- **Files installed (closure)**: `controls/Icon.tsx`, `controls/RangeSlider.tsx`, `controls/glass/draw.ts`, `controls/glass/physics.ts`, `controls/glass/runtime.ts`, `controls/glass/tokens.ts`, `controls/glass/useGlassCanvas.ts`, `controls/shared.ts`, `engine.ts`, `glass-counter.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (1): `range-slider-colors`
- **Docs**: https://liquidglass.onemorethink.dev/docs/slider

### Exported TypeScript (verbatim from `controls/RangeSlider.tsx`)

```ts
export type RangeSliderProps = {
  value?: number
  onChange?: (value: number) => void
  min?: number
  max?: number
  step?: number
  label?: string
  /** Submits the value with the form around it under this name. */
  name?: string
  theme?: Theme
  /** Colour of the filled part of the track: a hex, rgb() or named colour, not a CSS variable. Defaults to the kit's blue. */
  color?: string
  size?: 'sm' | 'md' | 'lg' | 'xl'
  startIcon?: IconName | 'none'
  endIcon?: IconName | 'none'
  showValue?: boolean
  /** At rest: 1 (default) = a flat white pill, 0 = clear glass. Held, it is always clear glass. */
  restFrost?: number
  /** Size of the lens while held: 1 (default) is the full lens, down to 0.57, where it is no taller than the thumb at rest. Its optics shrink with it. */
  lensScale?: number
  refraction?: number
  dispersion?: number
  rimIntensity?: number
  magnification?: number
  motionStretch?: number
  motionSmoothing?: number
  pressSpeed?: number
  pressBounce?: number
}

export function RangeSlider({
  value = 50,
  onChange,
  min = 0,
  max = 100,
  step = 1,
  label = 'Volume',
  name,
  theme,
  color,
  size = 'md',
  startIcon = 'none',
  endIcon = 'none',
  showValue = true,
  restFrost = 1,
  lensScale = 1,
  refraction = 37,
  dispersion = 0.12,
  rimIntensity = 0.55,
  magnification = 0,
  motionStretch = 3,
  motionSmoothing = 30,
  pressSpeed = PRESS.omega,
  pressBounce = 1 - PRESS.zeta,
}: RangeSliderProps)

export default RangeSlider
```

### Upstream docs text

> A range slider with a glass thumb: a small pill at rest that opens into a wide lens while you hold it.

> Demo: `src/docs/demos/range-slider.tsx` (full source in `docs-full.md`)

**Use it for**

- Picking a value on a continuous range: volume, brightness, opacity.

**Not for**

- Exact numbers the user must type: use a number input.
- Confirming one action: that is Slide to Confirm.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/slider.json
```

> Slider, Switch and Checkbox are drawn by their own renderer, in plain WebGL2 with no graphics library, and take their behaviour (keyboard, the label, the input a form reads) from UI SDK: `@ui-sdk/core` and `@ui-sdk/react`. The install command adds both; UI SDK is in beta, so it is added at the exact version this was built on.

#### Usage

```tsx
import { RangeSlider } from '@/components/liquid-glass/controls/RangeSlider'

const [volume, setVolume] = useState(60)

<RangeSlider label="Volume" value={volume} onChange={setVolume} />
```

Drag the glass, or press the track to bring it there. While held, the pill swells into a clear lens that bends the track and the fill beneath it, and squashes and stretches with its speed; released, it springs back to the small pill.

#### Examples

#### Colours

> Demo: `src/docs/demos/range-slider-colors.tsx` (full source in `docs-full.md`)

`color` is the filled part of the track; without it the slider is the kit's blue. The thumb stays white at rest and clear glass while held.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `number` | `50` | Current value. |
| `onChange` | `(value: number) => void` | — | Called with the new value. |
| `min / max / step` | `number` | `0 / 100 / 1` | The range and its step. |
| `label` | `string` | `'Volume'` | Label above the track; an empty string hides it. |
| `name` | `string` | — | Submits the value under this name with the form around it. |
| `showValue` | `boolean` | `true` | Shows the value next to the label. Its digits roll to the new value on drums (GlassCounter, in `glass-counter.tsx`), the way the value went. |
| `size` | `'sm' \| 'md' \| 'lg' \| 'xl'` | `'md'` | Track height 8, 12, 18 or 26 px; the glass scales with it. |
| `startIcon / endIcon` | `IconName \| 'none'` | `'none'` | Icons at either end of the track. |
| `color` | `string` | `'#3291FF'` | The filled part of the track: a hex, `rgb()` or named colour, not a CSS variable. |
| `theme` | `'light' \| 'dark'` | — | Overrides the page theme for this slider. |
| `restFrost` | `number` | `1` | The thumb at rest: 1 = a white pill, 0 = clear glass. Held, it is always clear glass. |
| `lensScale` | `number` | `1` | Size of the lens while held: 1 is the full lens, down to 0.57, where it is no taller than the thumb at rest. Its optics shrink with it. |
| `refraction` | `number` | `37` | How far the lens bends what lies beneath. |
| `dispersion / rimIntensity / magnification` | `number` | `0.12 / 0.55 / 0` | Colour fringing, rim light and zoom of the lens. |
| `motionStretch / motionSmoothing` | `number` | `3 / 30` | Squash and stretch with speed; how tightly the glass follows. |
| `pressSpeed / pressBounce` | `number` | `16 / 0.4` | The spring that opens and closes the lens. |

#### Accessibility

- A native range input does the work: arrow keys, Home, End and Page Up / Down, and screen readers announce the value.
- The `label` names the input.
- With reduced motion the glass follows without springs.

Source: https://liquidglass.onemorethink.dev/docs/slider

---

## 8. Switch — Flip

- **What**: The knob swells into clear glass as it crosses, then settles white.
- **Entry file**: `controls/Switch.tsx` (7535 B) — published
- **Import**: `import { Switch } from '@/components/liquid-glass/controls/Switch'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/switch.json`
- **Files installed (closure)**: `controls/Switch.tsx`, `controls/glass/draw.ts`, `controls/glass/physics.ts`, `controls/glass/runtime.ts`, `controls/glass/tokens.ts`, `controls/glass/useGlassCanvas.ts`, `controls/shared.ts`, `engine.ts`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (1): `switch-colors`
- **Docs**: https://liquidglass.onemorethink.dev/docs/switch

### Exported TypeScript (verbatim from `controls/Switch.tsx`)

```ts
export type SwitchProps = {
  checked?: boolean
  onChange?: (checked: boolean) => void
  label?: string
  description?: string
  theme?: Theme
  /** Colour of the track while on: a hex, rgb() or named colour, not a CSS variable. Defaults to the kit's blue. */
  color?: string
  size?: 'sm' | 'md' | 'lg'
  labelSide?: 'left' | 'right'
  disabled?: boolean
  /** Submits with the form around it under this name while on. */
  name?: string
  /** Pressed lens size relative to the resting knob. */
  lensScale?: number
  refraction?: number
  knobBounce?: number
}

export function Switch({
  checked = false,
  onChange,
  label = 'Notifications',
  description,
  theme,
  color,
  size = 'md',
  labelSide = 'right',
  disabled = false,
  name,
  lensScale = 1.55,
  refraction = 26,
  knobBounce = 0.3,
}: SwitchProps)

export default Switch
```

### Upstream docs text

> An on/off toggle whose knob swells into a clear lens while it crosses the track.

> Demo: `src/docs/demos/switch.tsx` (full source in `docs-full.md`)

**Use it for**

- A setting that takes effect at once: Wi-Fi, notifications, dark mode.

**Not for**

- A choice that is saved later with a form: use Checkbox.
- More than two states: use Tabs.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/switch.json
```

#### Usage

```tsx
import { Switch } from '@/components/liquid-glass/controls/Switch'

const [on, setOn] = useState(false)

<Switch label="Notifications" description="Banners and sounds" checked={on} onChange={setOn} />
```

Tap to flip, or hold the knob and drag it across. Needs UI SDK, like Slider.

#### Examples

#### Colours

> Demo: `src/docs/demos/switch-colors.tsx` (full source in `docs-full.md`)

`color` is the track while on; without it the switch is the kit's blue. The knob stays white. Without `onChange` a switch keeps its own state, starting from `checked`.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `checked` | `boolean` | `false` | On or off. |
| `onChange` | `(checked: boolean) => void` | — | Called with the new state. |
| `label` | `string` | `'Notifications'` | Text beside the switch; an empty string leaves the switch alone. |
| `description` | `string` | — | A second, quieter line under the label. |
| `name` | `string` | — | Submits with the form around it under this name. |
| `labelSide` | `'left' \| 'right'` | `'right'` | Which side the label sits on. |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Track height 22, 28 or 36 px. |
| `color` | `string` | `'#3291FF'` | The track while on: a hex, `rgb()` or named colour, not a CSS variable. |
| `theme` | `'light' \| 'dark'` | — | Overrides the page theme for this switch. |
| `disabled` | `boolean` | `false` | Dimmed and not interactive. |
| `lensScale` | `number` | `1.55` | Size of the travelling lens relative to the resting knob. |
| `refraction / knobBounce` | `number` | `26 / 0.3` | How far the lens bends the track; how much the knob overshoots. |

#### Accessibility

- A `<button role="switch">` with `aria-checked`: Space and Enter flip it.
- The `label` is a real `<label>` tied to the button.
- With reduced motion the knob simply jumps.

Source: https://liquidglass.onemorethink.dev/docs/switch

---

## 9. Checkbox — Tick

- **What**: Always glass: the mark draws itself beneath a clear cap that swells when pressed.
- **Entry file**: `controls/Checkbox.tsx` (6402 B) — published
- **Import**: `import { Checkbox } from '@/components/liquid-glass/controls/Checkbox'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/checkbox.json`
- **Files installed (closure)**: `controls/Checkbox.tsx`, `controls/glass/draw.ts`, `controls/glass/physics.ts`, `controls/glass/runtime.ts`, `controls/glass/tokens.ts`, `controls/glass/useGlassCanvas.ts`, `controls/shared.ts`, `engine.ts`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (1): `checkbox-colors`
- **Docs**: https://liquidglass.onemorethink.dev/docs/checkbox

### Exported TypeScript (verbatim from `controls/Checkbox.tsx`)

```ts
export type CheckboxProps = {
  checked?: boolean
  onChange?: (checked: boolean) => void
  label?: string
  description?: string
  theme?: Theme
  /** Colour of the box while checked: a hex, rgb() or named colour, not a CSS variable. Defaults to the kit's blue. */
  color?: string
  shape?: 'rounded' | 'circle'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  /** Submits with the form around it under this name while checked. */
  name?: string
  /** Lens swell while pressed. */
  swell?: number
}

/** Shared by Checkbox and RadioGroup: a glass cap over a recessed box whose mark draws beneath it. */
export function useGlassCap({
  box,
  radius,
  on,
  pressed,
  swell,
  color,
  drawMark,
}: {
  box: number
  radius: number
  on: boolean
  pressed: () => boolean
  swell: number
  color?: string
  drawMark: (ctx: CanvasRenderingContext2D, progress: number, cx: number, cy: number, box: number, tokens: GlassTokens) => void
})

export function Checkbox({
  checked = true,
  onChange,
  label = 'Remember this device',
  description,
  theme,
  color,
  shape = 'rounded',
  size = 'md',
  disabled = false,
  name,
  swell = 1.18,
}: CheckboxProps)

export default Checkbox
```

### Upstream docs text

> A checkbox under a cap of clear glass: the box and its mark are always seen through the lens.

> Demo: `src/docs/demos/checkbox.tsx` (full source in `docs-full.md`)

**Use it for**

- Choosing any number of items in a list or a form.
- Agreeing to something that is submitted later.

**Not for**

- A setting that takes effect at once: use Switch.
- One choice out of several: use Tabs.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/checkbox.json
```

#### Usage

```tsx
import { Checkbox } from '@/components/liquid-glass/controls/Checkbox'

const [remember, setRemember] = useState(true)

<Checkbox label="Remember this device" checked={remember} onChange={setRemember} />
```

The glass cap is there at rest, not only while pressed. Needs UI SDK, like Slider.

#### Examples

#### Colours

> Demo: `src/docs/demos/checkbox-colors.tsx` (full source in `docs-full.md`)

`color` is the box while checked; without it the checkbox is the kit's blue. The mark stays white.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `checked` | `boolean` | `true` | Checked or not. |
| `onChange` | `(checked: boolean) => void` | — | Called with the new state. |
| `label` | `string` | `'Remember this device'` | Text beside the box; an empty string leaves the box alone. |
| `description` | `string` | — | A second, quieter line under the label. |
| `name` | `string` | — | Submits with the form around it under this name. |
| `shape` | `'rounded' \| 'circle'` | `'rounded'` | A rounded square or a circle. |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Box size 18, 22 or 28 px. |
| `color` | `string` | `'#3291FF'` | The box while checked: a hex, `rgb()` or named colour, not a CSS variable. |
| `theme` | `'light' \| 'dark'` | — | Overrides the page theme for this checkbox. |
| `disabled` | `boolean` | `false` | Dimmed and not interactive. |
| `swell` | `number` | `1.18` | How much the cap grows while pressed. |

#### Accessibility

- A `<button role="checkbox">` with `aria-checked`: Space toggles it.
- The `label` is a real `<label>` tied to the button.
- With reduced motion the mark and the cap change without springs.

Source: https://liquidglass.onemorethink.dev/docs/checkbox

---

## 10. GlassSelect — Stretch

- **What**: The list and its button are one liquid: a neck stretches between them, thins and snaps.
- **Entry file**: `glass-select.tsx` (4185 B) — published
- **Import**: `import { GlassSelect } from '@/components/liquid-glass/glass-select'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/select.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-layer.tsx`, `glass-popup.tsx`, `glass-select.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (0): —
- **Docs**: https://liquidglass.onemorethink.dev/docs/select

### Exported TypeScript (verbatim from `glass-select.tsx`)

```ts
export type GlassSelectOption = { value: string; label: ReactNode; disabled?: boolean }

export type GlassSelectProps = {
  label: ReactNode
  options: GlassSelectOption[]
  value?: string | null
  defaultValue?: string | null
  onValueChange?: (value: string | null) => void
  placeholder?: string
  disabled?: boolean
  name?: string
  /** `quick`: it opens in 250 ms and shuts in 200 (Emil Kowalski's timings for a list that opens), the same motion played faster. Default: the page's tempo (`setGlassTempo`), else `default`, the time it was made with. */
  tempo?: GlassTempo
  className?: string
}

export function GlassSelect({ label, options, value, defaultValue, onValueChange, placeholder, disabled, name, tempo, className = '' }: GlassSelectProps)

export default GlassSelect
```

### Upstream docs text

> A select whose list swells out of its button as one body of glass, holds on by a neck that stretches and snaps, and closes by the same motion played backwards.

> Demo: `src/docs/demos/glass-select-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- Picking one option from a short list that should stay out of the way until asked for.
- A form field: the value is submitted under `name`.

**Not for**

- Two to five options that fit on one line: use Tabs.
- An on/off setting: use Switch.
- Several of these on one screen: one stretching list is a moment, a form full of them is noise.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/select.json
```

> The behaviour (keyboard, typeahead, focus, positioning, ARIA) comes from UI SDK, so Select needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import { GlassSelect } from '@/components/liquid-glass/glass-select'

const [speed, setSpeed] = useState<string | null>(null)

<GlassSelect
  label="Delivery"
  placeholder="Choose a speed"
  value={speed}
  onValueChange={setSpeed}
  options={[
    { value: 'standard', label: 'Standard' },
    { value: 'express', label: 'Express' },
    { value: 'pickup', label: 'Pickup', disabled: true },
  ]}
/>
```

Opening, the list swells out of the whole button, the neck between them stretches and snaps, both halves take the jolt and the options arrive one after another. Closing is the opening played backwards, frame for frame; reopen it on the way and it carries on from there. The button wears Button's glass, with its light and shadow. Once the neck lets go, the list settles into Card's frost with no light of its own: a thin line draws its edge and a soft shadow lifts it off the page. The glass is clear, so it needs something behind it to bend.

#### Your own popup

The stretch is not tied to a select. `GlassPopup`, which ships with it, puts the same motion on any control and the surface it opens (a menu, a popover):

```tsx
import { GlassPopupAnchor, GlassPopupSurface, useGlassPopup } from '@/components/liquid-glass'

const popup = useGlassPopup()

<MenuTrigger data-glass-host className="rounded-full px-5 h-12 bg-white/60 dark:bg-white/10">
  <GlassPopupAnchor popup={popup} />
  Options
</MenuTrigger>
<MenuContent data-glass-popup data-glass-skip sideOffset={12} className="rounded-3xl p-1.5">
  <GlassPopupSurface popup={popup} />
  <div role="menu">
    <MenuItem style={{ '--glass-i': 0 }}>Rename</MenuItem>
    <MenuItem style={{ '--glass-i': 1 }}>Duplicate</MenuItem>
  </div>
</MenuContent>
```

- `GlassPopupAnchor` is the first child of the control (marked `data-glass-host`); `GlassPopupSurface` is the first child of the content (marked `data-glass-popup`).
- The content carries `data-open` while open and `data-ending-style` while it closes, and stays mounted until its animations finish: UI SDK's popups do this.
- Items are `role="option"`, `role="menuitem"` or `data-glass-item`; `--glass-i` is each one's place in the queue.
- The surface takes its corners from the content's own `rounded-*` class; leave about 12 px between it and the control for the neck.

> Speed: the preview above has a Default / Quick switch. Quick plays Emil Kowalski's timings; the default is the speed the glass was made with. Set it on one component with `tempo`, or for the whole page once with `setGlassTempo('quick')`; the prop wins over the page. Nothing extra to install.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `tempo` | `'default' \| 'quick'` | `'default'` | On `GlassSelect`: `quick`: it opens in 250 ms and closes in 200 (Emil Kowalski's timings), the same motion played faster. Left out: the page's tempo (`setGlassTempo`), else `default`, the speed it was made with. |
| `label` | `ReactNode` | — | The field's label, tied to the button. |
| `options` | `{ value: string; label: ReactNode; disabled?: boolean }[]` | — | The choices, in order. |
| `value` | `string \| null` | — | The selected value (controlled). `null` = nothing selected. |
| `defaultValue` | `string \| null` | — | The starting value when the select keeps its own state. |
| `onValueChange` | `(value: string \| null) => void` | — | Called with the new value. |
| `placeholder` | `string` | — | Shown on the button while nothing is selected. |
| `name` | `string` | — | Submits the value with a form under this name. |
| `disabled` | `boolean` | `false` | Dimmed and not interactive. |
| `className` | `string` | — | Classes for the field (label and button); it is 16rem wide by default. |
| `useGlassPopup({ matchWidth })` | `boolean` | `false` | Your own popup: keep the surface exactly as wide as its control. |

#### Accessibility

- A `combobox` button that opens a `listbox` (the WAI-ARIA select pattern), labelled by `label`.
- Arrow keys, Home and End move through the options, typing a letter jumps to a match, Enter selects, Escape closes and returns focus to the button. Disabled options are skipped.
- With reduced motion the list opens and closes at once, with no stretch or jolt.
- Without WebGL2 it is a plain frosted list.

Source: https://liquidglass.onemorethink.dev/docs/select

---

## 11. GlassButtonGroup — Share

- **What**: Several buttons, one body of glass.
- **Entry file**: `glass-button-group.tsx` (14027 B) — published
- **Import**: `import { GlassButtonGroup, GlassButtonGroupItem, GlassButtonGroupSeparator, GlassButtonGroupText } from '@/components/liquid-glass'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/button-group.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-button-group.tsx`, `glass-layer.tsx`, `glass-popup.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (2): `glass-button-group-split`, `glass-button-group-vertical`
- **Docs**: https://liquidglass.onemorethink.dev/docs/button-group

### Exported TypeScript (verbatim from `glass-button-group.tsx`)

```ts
export type GlassButtonGroupSize = 'sm' | 'md' | 'lg'

export type GlassButtonGroupOrientation = 'horizontal' | 'vertical'

export type GlassButtonGroupProps = {
  children?: ReactNode
  /** Side by side (default) or stacked. */
  orientation?: GlassButtonGroupOrientation
  /** Height of a horizontal group: 32, 40 or 48 px. Its items follow. */
  size?: GlassButtonGroupSize
  /** Glass look. Default `tinted`: white, or the colour of your own `bg-*` class. `clear` bends the page behind it. */
  material?: GlassMaterial
  /** Clear glass: how much tint covers the backdrop (0–1). */
  tint?: number
  /** Stops every item from being used. They stay reachable with the arrow keys, so the group keeps its tab stop. */
  disabled?: boolean
  /** Whether the arrow keys wrap from the last item to the first (default true). Set on the outermost group. */
  loop?: boolean
  /** `quick`: a label or an icon that changes comes in over 250 ms instead of about 400 (Emil Kowalski's timings). Default: the page's tempo (`setGlassTempo`), else `default`. Set on the outermost group. */
  tempo?: GlassTempo
  className?: string
} & Omit<HTMLAttributes<HTMLDivElement>, 'children' | 'className'>

export type GlassButtonGroupItemProps = {
  children?: ReactNode
  /** Render the item on the single child element (a router `<Link>`, a menu trigger) instead of a `<button>`. */
  asChild?: boolean
  /**
   * The item's word, for an item that is an icon: under the pointer or with the keyboard's focus
   * on it the word comes in beside the icon, and goes again after; under a finger it stays a
   * moment. It is the item's `aria-label` too, unless you give one. `--glass-open: 1` on the
   * item keeps the word shown: `className="sm:[--glass-open:1]"` is a label where there is room
   * and an icon that shows its word where there is not. Not with `asChild`.
   */
  reveal?: string
  className?: string
} & Omit<ButtonHTMLAttributes<HTMLButtonElement>, 'children' | 'className'>

export function GlassButtonGroup({
  children,
  orientation = 'horizontal',
  size = 'md',
  material = 'tinted',
  tint,
  disabled,
  loop,
  tempo,
  className = '',
  ...rest
}: GlassButtonGroupProps)

/** One action of the group: a plain button that lies in the group's glass. */
export function GlassButtonGroupItem({ children, asChild = false, reveal, className = '', type = 'button', ...rest }: GlassButtonGroupItemProps)

/** A hairline between two items. It turns with the group. */
export function GlassButtonGroupSeparator({ className = '' }: { className?: string })

/** Text that is not a button: a unit, a count, a label for the items next to it. */
export function GlassButtonGroupText({ children, className = '', ...rest }: { children?: ReactNode; className?: string } & Omit<HTMLAttributes<HTMLSpanElement>, 'children' | 'className'>)

export default GlassButtonGroup
```

### Upstream docs text

> Related actions in one body of glass. The buttons share a single lens: point at any of them and the whole body swells.

> Demo: `src/docs/demos/glass-button-group-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- Two to five actions on the same thing: a message toolbar, map controls, a split button.
- A main action with its options next to it, divided by a separator.

**Not for**

- Choosing between options, where one stays selected: use Tabs.
- A single action: use Button.
- Unrelated actions: one body says they belong together.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/button-group.json
```

> The group is a toolbar, and its behaviour (one tab stop, the arrow keys between its items, disabled items that stay reachable, ARIA) comes from UI SDK, so Button Group needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import {
  GlassButtonGroup,
  GlassButtonGroupItem,
  GlassButtonGroupSeparator,
  GlassButtonGroupText,
} from '@/components/liquid-glass'

<GlassButtonGroup aria-label="Message">
  <GlassButtonGroupItem onClick={archive}>Archive</GlassButtonGroupItem>
  <GlassButtonGroupItem onClick={report}>Report</GlassButtonGroupItem>
  <GlassButtonGroupSeparator />
  <GlassButtonGroupItem aria-label="More"><Ellipsis /></GlassButtonGroupItem>
</GlassButtonGroup>
```

The group is the glass, and the glass is Button's, with its light and shadow. It is tinted white, on light and dark pages alike, unless you colour it. Its items are plain buttons lying in it, with no glass of their own. Do not put a Button inside: a lens within a lens bends nothing. The items get no background of their own under the pointer: the glass answers for the whole group.

#### Together and apart

Nest groups to keep some actions in one body and others on their own. The outer group draws no glass: it only lays the inner ones out with space between them, and a group with a single item is a button standing apart.

```tsx
<GlassButtonGroup aria-label="Message">
  <GlassButtonGroup>
    <GlassButtonGroupItem aria-label="Back" className="px-0"><ArrowLeft /></GlassButtonGroupItem>
  </GlassButtonGroup>
  <GlassButtonGroup>
    <GlassButtonGroupItem>Archive</GlassButtonGroupItem>
    <GlassButtonGroupItem>Report</GlassButtonGroupItem>
  </GlassButtonGroup>
</GlassButtonGroup>
```

#### An icon that shows its word

Give an icon item its word with `reveal`: under the pointer, or with the keyboard's focus on it, the word comes in beside the icon and goes again after. Under a finger it comes in too, and stays a moment after the finger has lifted. The icon stays where it is; the body grows to make room for the word, in 320 ms that begin as gently as they end, and the bodies beside it move over, their glass with them. The word is the item's `aria-label` too, so it needs no other. The item is square at rest by itself: leave `px-0` out. `--glass-open: 1` on the item keeps the word shown, so a breakpoint class such as `sm:[--glass-open:1]` gives a label where there is room and an icon that shows its word where there is not. In the example above Back and Snooze are always icons, and Archive and Report are on a phone. The change is `GlassReveal` of `glass-layer.tsx` with `keep`; without it the word takes the icon's place, as in the header of a Toast list. Use it, with `GLASS_REVEAL` for the timing and `followGlass` for the glass beside it, for a button of your own.

```tsx
<GlassButtonGroup aria-label="Message">
  <GlassButtonGroup>
    <GlassButtonGroupItem reveal="Back" onClick={back}><ArrowLeft /></GlassButtonGroupItem>
  </GlassButtonGroup>
  <GlassButtonGroup>
    <GlassButtonGroupItem>Archive</GlassButtonGroupItem>
    <GlassButtonGroupItem>Report</GlassButtonGroupItem>
  </GlassButtonGroup>
</GlassButtonGroup>
```

#### With a menu

For the actions that do not fit, wrap one group in a Menu and put its trigger on the three dots with `asChild`: the group's glass grows into the menu and the dots go, and it runs back the same way. The example above does it. A Dropdown Menu works the same way. See Menu and Dropdown Menu.

#### Examples

#### Tinted, split, text and sizes

> Demo: `src/docs/demos/glass-button-group-split.tsx` (full source in `docs-full.md`)

Colour the glass with a normal class on the group, such as `bg-blue-600 text-white`; `material="clear"` makes it clear glass that bends the page. A separator between a main action and a small second item makes a split button. `GlassButtonGroupText` is text that is not a button: a unit, a branch name, a count.

#### Vertical

> Demo: `src/docs/demos/glass-button-group-vertical.tsx` (full source in `docs-full.md`)

`orientation="vertical"` stacks the items; the separators turn with them and the body takes corners that sit concentric with its items. For icon-only items, add `px-0` to keep them square and give each an `aria-label`.

> Speed: the preview above has a Default / Quick switch. Quick plays Emil Kowalski's timings; the default is the speed the glass was made with. Set it on one component with `tempo`, or for the whole page once with `setGlassTempo('quick')`; the prop wins over the page. Nothing extra to install.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `tempo` | `'default' \| 'quick'` | `'default'` | On `GlassButtonGroup`: `quick`: the label changes in 250 ms instead of about 400 (Emil Kowalski's timings). Left out: the page's tempo (`setGlassTempo`), else `default`, the speed it was made with. |
| `orientation` | `'horizontal' \| 'vertical'` | `'horizontal'` | Side by side or stacked. |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Height of a horizontal group: 32, 40 or 48 px. The items follow. |
| `material` | `'tinted' \| 'clear'` | `'tinted'` | Tinted is white, or the colour of your own `bg-*` class; clear bends the page. |
| `tint` | `number` | `0.6` | Clear glass only: how much tint covers the backdrop (0–1). |
| `disabled` | `boolean` | `false` | Stops every item from being used. They stay reachable with the arrow keys, so the group keeps its tab stop. |
| `loop` | `boolean` | `true` | Whether the arrow keys wrap from the last item to the first. Set it on the outermost group. |
| `…rest` | `div attributes` | — | Passed to the group (`aria-label`, `className`…). |
| `GlassButtonGroupItem asChild` | `boolean` | `false` | Render the item on its single child element (a router `<Link>`, which stays a link) instead of a `<button>`. Otherwise it takes button attributes (`onClick`, `disabled`…); a disabled item stays reachable with the arrow keys and does nothing when pressed. |
| `GlassButtonGroupItem reveal` | `string` | — | The word of an item that is an icon: under the pointer or the keyboard's focus it comes in beside the icon, and goes again after; under a finger it stays a moment. It is the item's `aria-label` too, unless you give one. `--glass-open: 1` on the item keeps the word shown (`sm:[--glass-open:1]`). Not with `asChild`. |
| `GlassButtonGroupSeparator` | `className` | — | A hairline between two items. It turns with the group. |
| `GlassButtonGroupText` | `span attributes` | — | Text that is not a button. |

#### Accessibility

- The group has `role="toolbar"`: name it with `aria-label` or `aria-labelledby`. A group nested in it is a `group` of the same toolbar.
- Tab stops in the group once, on the item focused last. The arrow keys move between the items (up and down in a vertical group), Home and End go to the first and the last, and Tab leaves.
- Every item is a real `<button>`: Enter and Space press it. A disabled item keeps its place among the arrow keys with `aria-disabled`, so a screen reader still finds it.
- Icon-only items need an `aria-label`. Separators are `role="separator"`.
- Without WebGL2 it keeps its plain CSS colour.

Source: https://liquidglass.onemorethink.dev/docs/button-group

---

## 12. GlassDropdownMenu — Open

- **What**: Actions pour out of the control that opens them, a whole button group included.
- **Entry file**: `glass-dropdown-menu.tsx` (7553 B) — published
- **Import**: `import { GlassDropdownMenu, GlassDropdownMenuTrigger, GlassDropdownMenuContent, GlassDropdownMenuItem, GlassDropdownMenuSeparator } from '@/components/liquid-glass/glass-dropdown-menu'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/dropdown-menu.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-dropdown-menu.tsx`, `glass-layer.tsx`, `glass-popup.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (2): `glass-dropdown-menu-stretch`, `glass-dropdown-menu-group`
- **Docs**: https://liquidglass.onemorethink.dev/docs/dropdown-menu

### Exported TypeScript (verbatim from `glass-dropdown-menu.tsx`)

```ts
export type GlassDropdownMenuProps = MenuProps & {
  /**
   * The control itself unfolds into the menu (Popover's opening). `center`: the menu lies around
   * it. `edge`: from the control's own edge, growing away from it. Left out, the list swells out
   * of the control on a neck.
   */
  over?: 'center' | 'edge'
  /**
   * With `over`: which way the menu comes into place. `top` (default): the control is thrown down
   * and the menu comes down from above. `bottom`: the other way up.
   */
  from?: 'top' | 'bottom'
  /** `quick`: it opens in 250 ms and shuts in 200 (Emil Kowalski's timings for a list that opens), the same motion played faster. Default: the page's tempo (`setGlassTempo`), else `default`, the time it was made with. */
  tempo?: GlassTempo
}

export type GlassDropdownMenuTriggerProps = {
  children?: ReactNode
  /** Put the trigger on the single child element (a GlassButtonGroupItem) instead of a glass button of its own. */
  asChild?: boolean
  className?: string
} & Omit<ComponentProps<typeof MenuTrigger>, 'children' | 'className' | 'render'>

export type GlassDropdownMenuContentProps = { children?: ReactNode; className?: string } & Omit<ComponentProps<typeof MenuContent>, 'children' | 'className' | 'render'>

export type GlassDropdownMenuItemProps = { className?: string } & Omit<ComponentProps<typeof MenuItem>, 'className' | 'render'>

export function GlassDropdownMenu({ children, over, from = 'top', tempo, ...options }: GlassDropdownMenuProps)

/** The control that opens the menu: a glass button of its own, or with `asChild` your own element inside a GlassButtonGroup. */
export function GlassDropdownMenuTrigger({ children, asChild = false, className = '', ...rest }: GlassDropdownMenuTriggerProps)

/** The list, centred on its control unless `align` says otherwise. Its children are items and separators; they arrive one after another (with `over`, together). */
export function GlassDropdownMenuContent({ children, className = '', sideOffset, align = 'center', ...rest }: GlassDropdownMenuContentProps)

/** An action. Pressing it runs `onSelect` and closes the menu. `destructive` paints it red. */
export function GlassDropdownMenuItem({ className = '', ...rest }: GlassDropdownMenuItemProps)

/** A hairline between items. */
export function GlassDropdownMenuSeparator({ className = '', style }: { className?: string; style?: CSSProperties })

export default GlassDropdownMenu
```

### Upstream docs text

> A menu of actions that swells out of the control that opens it as one body of glass: a button of its own, or a whole Button Group.

> Demo: `src/docs/demos/glass-dropdown-menu-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- A handful of actions on one thing, kept out of the way until asked for: Rename, Duplicate, Delete.
- The overflow of a Button Group: the three dots at its end.

**Not for**

- Picking a value that stays selected: use Select.
- Two or three actions that fit on screen: show them in a Button Group.
- Several of these on one screen: one stretching list is a moment, many are noise.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/dropdown-menu.json
```

> The behaviour (keyboard, typeahead, focus, positioning, ARIA) comes from UI SDK, so Dropdown Menu needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import {
  GlassDropdownMenu,
  GlassDropdownMenuContent,
  GlassDropdownMenuItem,
  GlassDropdownMenuSeparator,
  GlassDropdownMenuTrigger,
} from '@/components/liquid-glass/glass-dropdown-menu'

<GlassDropdownMenu over="center">
  <GlassDropdownMenuTrigger>Options</GlassDropdownMenuTrigger>
  <GlassDropdownMenuContent>
    <GlassDropdownMenuItem onSelect={rename}>Rename</GlassDropdownMenuItem>
    <GlassDropdownMenuItem onSelect={duplicate}>Duplicate</GlassDropdownMenuItem>
    <GlassDropdownMenuSeparator />
    <GlassDropdownMenuItem destructive onSelect={remove}>Delete</GlassDropdownMenuItem>
  </GlassDropdownMenuContent>
</GlassDropdownMenu>
```

With `over="center"` on `GlassDropdownMenu`, the button itself unfolds into the menu, which settles around it with the button in its middle: Popover's opening. `over="edge"` grows it from the button's own edge instead, and `from="bottom"` brings it up from below where it comes down from above by default. Closing folds it back into the button. The menu stays where it is instead of flipping, so keep the button away from the top and bottom of the screen. The trigger wears Button's clear glass, so it needs something behind it to bend.

#### Opening on a neck

Leave `over` out for Select's motion: the list swells out of the whole trigger, the neck between them stretches and snaps, and the items arrive one after another; closing plays it backwards. It flips when there is no room.

#### A list that stretches out of its button

> Demo: `src/docs/demos/glass-dropdown-menu-stretch.tsx` (full source in `docs-full.md`)

#### Out of a Button Group

Wrap one group and the content in the menu, and put the trigger on one of the group's items with `asChild`. The whole group is then the anchor: the menu comes out of its body and takes its colour, white included. Wrap only the group that opens the menu.

```tsx
<GlassDropdownMenu over="center">
  <GlassButtonGroup>
    <GlassDropdownMenuTrigger asChild>
      <GlassButtonGroupItem aria-label="More" className="px-0"><Ellipsis /></GlassButtonGroupItem>
    </GlassDropdownMenuTrigger>
  </GlassButtonGroup>
  <GlassDropdownMenuContent>
    <GlassDropdownMenuItem>Mark as read</GlassDropdownMenuItem>
    <GlassDropdownMenuItem destructive>Delete</GlassDropdownMenuItem>
  </GlassDropdownMenuContent>
</GlassDropdownMenu>
```

#### The three dots of a toolbar

> Demo: `src/docs/demos/glass-dropdown-menu-group.tsx` (full source in `docs-full.md`)

> Speed: the preview above has a Default / Quick switch. Quick plays Emil Kowalski's timings; the default is the speed the glass was made with. Set it on one component with `tempo`, or for the whole page once with `setGlassTempo('quick')`; the prop wins over the page. Nothing extra to install.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `tempo` | `'default' \| 'quick'` | `'default'` | On `GlassDropdownMenu`: `quick`: it opens in 250 ms and closes in 200 (Emil Kowalski's timings), the same motion played faster. Left out: the page's tempo (`setGlassTempo`), else `default`, the speed it was made with. |
| `open / defaultOpen / onOpenChange` | `boolean / boolean / (open: boolean) => void` | — | On `GlassDropdownMenu`: control the menu yourself, or let it keep its own state. |
| `over` | `'center' \| 'edge'` | — | On `GlassDropdownMenu`: the button unfolds into the menu. `center`: the menu settles around it. `edge`: it grows from the button's own edge, away from it. Left out, the list swells out of the control on a neck. |
| `from` | `'top' \| 'bottom'` | `'top'` | On `GlassDropdownMenu`, with `over`: which way the menu comes into place. `top`: the button is thrown down and the menu comes down from above. `bottom`: the other way up. |
| `GlassDropdownMenuTrigger asChild` | `boolean` | `false` | Put the trigger on its single child (a `GlassButtonGroupItem`) instead of a glass button of its own. |
| `GlassDropdownMenuContent side / align` | `'top' \| 'bottom' / 'start' \| 'center' \| 'end'` | `'bottom' / 'center'` | Where the list opens against the trigger: below and centred by default. It flips when there is no room. |
| `GlassDropdownMenuContent sideOffset` | `number` | `12` | The gap between the control and the list, where the neck stretches. With `over="center"`, passing it places the menu yourself. |
| `GlassDropdownMenuItem onSelect` | `() => void` | — | Runs when the item is pressed; the menu then closes (`closeOnSelect={false}` keeps it open). |
| `GlassDropdownMenuItem destructive` | `boolean` | `false` | Paints the item red, for Delete. |
| `GlassDropdownMenuItem disabled` | `boolean` | `false` | Dimmed and skipped by the keyboard. |
| `GlassDropdownMenuSeparator` | `className` | — | A hairline between items. |

#### Accessibility

- A button with `aria-haspopup` that opens a `menu` of `menuitem`s (the WAI-ARIA menu button pattern).
- Arrow keys, Home and End move through the items, typing a letter jumps to a match, Enter runs the item, Escape closes and returns focus to the trigger.
- An icon-only trigger needs an `aria-label`.
- With reduced motion the list opens and closes at once. Without WebGL2 it is a plain frosted list.

Source: https://liquidglass.onemorethink.dev/docs/dropdown-menu

---

## 13. GlassPopover — Unfold

- **What**: The button unfolds into a small surface, right where it is.
- **Entry file**: `glass-popover.tsx` (8241 B) — published
- **Import**: `import { GlassPopover, GlassPopoverTrigger, GlassPopoverContent, GlassPopoverTitle, GlassPopoverDescription, GlassPopoverClose } from '@/components/liquid-glass/glass-popover'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/popover.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-layer.tsx`, `glass-popover.tsx`, `glass-popup.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (0): —
- **Docs**: https://liquidglass.onemorethink.dev/docs/popover

### Exported TypeScript (verbatim from `glass-popover.tsx`)

```ts
export type GlassPopoverProps = PopoverProps & {
  /**
   * Which way the popover comes into place. `bottom` (default): the button is thrown up and the
   * popover comes up from below. `top`: the button is thrown down and it comes down from above.
   */
  from?: 'top' | 'bottom'
  /** `quick`: it opens in 250 ms and shuts in 200 (Emil Kowalski's timings for a list that opens), the same motion played faster. Default: the page's tempo (`setGlassTempo`), else `default`, the time it was made with. */
  tempo?: GlassTempo
}

export type GlassPopoverTriggerProps = { children?: ReactNode; className?: string } & Omit<ComponentProps<typeof PopoverTrigger>, 'children' | 'className' | 'render'>

export type GlassPopoverContentProps = {
  children?: ReactNode
  className?: string
  /**
   * Where the popover lies over its button. `center` (default): around it, the button in its
   * middle. `edge`: from the button's own edge, growing away from it (see `side`).
   */
  over?: 'center' | 'edge'
  /** With `over="edge"`: which way the popover grows from its button, down (`bottom`) or up (`top`). It flips when there is no room. */
  side?: 'top' | 'bottom'
} & Omit<ComponentProps<typeof PopoverContent>, 'children' | 'className' | 'render' | 'side' | 'inline'>

export type GlassPopoverCloseProps = {
  /** `quiet`: a soft button in the popover's own tone. `solid`: the main action. */
  variant?: 'quiet' | 'solid'
  className?: string
} & Omit<ComponentProps<typeof PopoverClose>, 'className' | 'render'>

export function GlassPopover({ children, from = 'bottom', tempo, ...options }: GlassPopoverProps)

/** The button that unfolds into the popover: Select's button, in Button's glass with its light and shadow. */
export function GlassPopoverTrigger({ children, className = '', ...rest }: GlassPopoverTriggerProps)

/** The popover, around its button (`over="edge"`: from its edge) and centred on it unless `align` says otherwise. Its children are yours. Pass `sideOffset` to place it yourself. */
export function GlassPopoverContent({ children, className = '', over = 'center', side = 'bottom', align = 'center', sideOffset, ...rest }: GlassPopoverContentProps)

/** Names the popover (an `h2`). */
export function GlassPopoverTitle({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof PopoverTitle>, 'className' | 'render'>)

/** Says what the popover is for (a `p`). */
export function GlassPopoverDescription({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof PopoverDescription>, 'className' | 'render'>)

/** A button that closes the popover; `onClick` runs as it does. */
export function GlassPopoverClose({ variant = 'quiet', className = '', ...rest }: GlassPopoverCloseProps)

export default GlassPopover
```

### Upstream docs text

> A small surface its button unfolds into, right where the button is: the button lets go of its label, its glass grows over it into the popover and settles, and closing folds it back.

> Demo: `src/docs/demos/glass-popover-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- A little more about one control, or a few choices for it, without leaving the page: a reminder time, a colour, a short field.
- Content that belongs to the button and should come out of it and go back into it.

**Not for**

- A plain list of actions: use Dropdown Menu. Picking a value for a form: use Select.
- A hint shown on hover: the button is hidden while the popover is out, so it must be pressed.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/popover.json
```

> The behaviour (the top layer, positioning, focus, Escape, the outside press, ARIA) comes from UI SDK, so Popover needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import {
  GlassPopover,
  GlassPopoverClose,
  GlassPopoverContent,
  GlassPopoverTitle,
  GlassPopoverTrigger,
} from '@/components/liquid-glass/glass-popover'

<GlassPopover>
  <GlassPopoverTrigger>Remind me</GlassPopoverTrigger>
  <GlassPopoverContent>
    <GlassPopoverTitle>Remind me</GlassPopoverTitle>
    <GlassPopoverClose onClick={() => remind('hour')}>In an hour</GlassPopoverClose>
    <GlassPopoverClose onClick={() => remind('tomorrow')}>Tomorrow morning</GlassPopoverClose>
  </GlassPopoverContent>
</GlassPopover>
```

The popover settles around the button, the button in its middle (`over="edge"` grows it from the button's own edge instead, downwards unless `side` says otherwise). Around the button it stays where it is instead of flipping, so keep the button away from the top and bottom of the screen. Opening, the label goes and a surface comes out of the button, in its own frosted glass from the first frame; its own weight throws it a little way and it comes up into place from below (`from="top"` on `GlassPopover`: down from above), it lands a little past its size and settles, and its corners come last. The content is inside from the start, moves with the glass on both sides, and fades up and sharpens as the glass arrives. The press's light grows with it and reaches the content, and the shadow goes along. Closing is a calmer motion of its own: the content fades first, the surface slides back into the button and slows as it lands, and the button swells a little as it takes it while its label comes back letter by letter. A press on a Close part lights the surface where it lands, and that light goes into the button with it and fades there. While it is out the button is hidden, so it closes by a press outside, Escape or a Close part.

#### Your own surface

The motion is `GlassPopup`'s second way out, and it is not tied to a popover. For a surface of your own, `useGlassPopup({ opening: 'morph' })` turns any control into what it opens (a menu, say); the surface should lie over its control, so give its content a negative `sideOffset`, the control's height:

```tsx
import { GlassPopupAnchor, GlassPopupSurface, useGlassPopup } from '@/components/liquid-glass'

const popup = useGlassPopup({ opening: 'morph' })

<MenuTrigger data-glass-host className="rounded-full px-5 h-12 bg-white/60 dark:bg-white/10">
  <GlassPopupAnchor popup={popup} />
  <span>Actions</span>
</MenuTrigger>
<MenuContent data-glass-popup data-glass-skip sideOffset={-48} className="rounded-3xl p-1.5">
  <GlassPopupSurface popup={popup} />
  <div data-glass-list>
    <MenuItem>Rename</MenuItem>
    <MenuItem>Duplicate</MenuItem>
  </div>
</MenuContent>
```

- What rides the glass is the element marked `data-glass-list` (or `role="menu"` / `role="listbox"`) inside the content: wrap your content in one.
- The control keeps its place while the surface is out, with its label hidden: it is the surface now.
- The surface takes its corners from the content's own `rounded-*` class.

> Speed: the preview above has a Default / Quick switch. Quick plays Emil Kowalski's timings; the default is the speed the glass was made with. Set it on one component with `tempo`, or for the whole page once with `setGlassTempo('quick')`; the prop wins over the page. Nothing extra to install.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `tempo` | `'default' \| 'quick'` | `'default'` | On `GlassPopover`: `quick`: it opens in 250 ms and closes in 200 (Emil Kowalski's timings), the same motion played faster. Left out: the page's tempo (`setGlassTempo`), else `default`, the speed it was made with. |
| `open / defaultOpen / onOpenChange` | `boolean / boolean / (open: boolean) => void` | — | On `GlassPopover`: control the popover yourself, or let it keep its own state. |
| `modal` | `boolean \| 'trap-focus'` | `false` | `false` leaves the page usable, and focus leaving the popover closes it; `true` makes the page inert. |
| `GlassPopoverTrigger className` | `string` | — | Classes for the button: 3rem tall with Button's glass by default. Any height works: the popover follows it. |
| `from` | `'bottom' \| 'top'` | `'bottom'` | On `GlassPopover`: which way the popover comes into place. `bottom`: the button is thrown up and the popover comes up from below. `top`: the button is thrown down and it comes down from above. |
| `GlassPopoverContent over` | `'center' \| 'edge'` | `'center'` | Where it lies over the button: around it, the button in its middle, or from the button's own edge. |
| `GlassPopoverContent side / align` | `'top' \| 'bottom' / 'start' \| 'center' \| 'end'` | `'bottom' / 'center'` | `side`, with `over="edge"`: which way it grows from the button (down or up); it flips when there is no room. `align`: how it lines up with the button. |
| `GlassPopoverContent sideOffset` | `number` | — | Place it yourself. Left out, the popover lies over the button as `over` says. |
| `GlassPopoverContent className` | `string` | — | Classes for the popover: `w-72`, `rounded-[26px]`, `p-4` by default. |
| `GlassPopoverTitle / GlassPopoverDescription` | `className` | — | Name the popover and say what it is for. |
| `GlassPopoverClose variant` | `'quiet' \| 'solid'` | `'quiet'` | A soft button in the popover's own tone, or the main action. It closes the popover; `onClick` runs as it does. |

#### Accessibility

- A button with `aria-expanded` that opens a `dialog` named by its title.
- Focus moves into the popover as it opens. Escape, a press outside, focus leaving and every Close part close it, and focus returns to the button.
- An icon-only button needs an `aria-label`.
- With reduced motion the popover opens and closes at once. Without WebGL2 it is a plain frosted panel.

Source: https://liquidglass.onemorethink.dev/docs/popover

---

## 14. GlassMenu — Grow

- **What**: The button's glass grows into a full menu, on whichever side the menu lies.
- **Entry file**: `glass-menu.tsx` (12086 B) — published
- **Import**: `import { GlassMenu, GlassMenuTrigger, GlassMenuContent, GlassMenuItem, GlassMenuCheckboxItem, GlassMenuRadioGroup, GlassMenuRadioItem, GlassMenuGroup, GlassMenuLabel, GlassMenuShortcut, GlassMenuSeparator, GlassMenuSub, GlassMenuSubTrigger, GlassMenuSubContent } from '@/components/liquid-glass/glass-menu'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/menu.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-card.tsx`, `glass-layer.tsx`, `glass-menu.tsx`, `glass-popup.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (3): `glass-menu-sides`, `glass-menu-options`, `glass-button-group-basic`
- **Docs**: https://liquidglass.onemorethink.dev/docs/menu

### Exported TypeScript (verbatim from `glass-menu.tsx`)

```ts
export type GlassMenuProps = MenuProps & {
  /** `quick`: it opens in 250 ms and shuts in 200 (Emil Kowalski's timings for a list that opens), the same motion played faster. Default: the page's tempo (`setGlassTempo`), else `default`, the time it was made with. */
  tempo?: GlassTempo
}

export type GlassMenuTriggerProps = {
  children?: ReactNode
  /** Render the trigger on the single child element: a GlassButtonGroupItem, whose group's glass then grows into the menu. */
  asChild?: boolean
  className?: string
} & Omit<ComponentProps<typeof MenuTrigger>, 'children' | 'className' | 'render'>

export type GlassMenuContentProps = { children?: ReactNode; className?: string } & Omit<ComponentProps<typeof MenuContent>, 'children' | 'className' | 'render'>

export type GlassMenuItemProps = { className?: string } & Omit<ComponentProps<typeof MenuItem>, 'className' | 'render'>

export type GlassMenuCheckboxItemProps = { children?: ReactNode; className?: string } & Omit<ComponentProps<typeof MenuCheckboxItem>, 'children' | 'className' | 'render'>

export type GlassMenuRadioItemProps = { children?: ReactNode; className?: string } & Omit<ComponentProps<typeof MenuRadioItem>, 'children' | 'className' | 'render'>

export type GlassMenuSubTriggerProps = { children?: ReactNode; className?: string } & Omit<ComponentProps<typeof MenuSubTrigger>, 'children' | 'className' | 'render'>

export function GlassMenu({ children, tempo, ...options }: GlassMenuProps)

/**
 * The button whose glass becomes the menu. Round it for a single icon (`className="w-12 px-0"`, with an `aria-label`).
 * With `asChild`, an item of a GlassButtonGroup inside the GlassMenu: the group's glass is the one that grows.
 */
export function GlassMenuTrigger({ children, asChild = false, className = '', ...rest }: GlassMenuTriggerProps)

/** The menu. `side` (default `bottom`) and `align` (default `start`) say where it lies against its button; it flips when there is no room. */
export function GlassMenuContent({ children, className = '', side = 'bottom', align = 'start', sideOffset = 8, ...rest }: GlassMenuContentProps)

/** An action. Pressing it runs `onSelect` and closes the menu. `destructive` paints it red. */
export function GlassMenuItem({ className = '', ...rest }: GlassMenuItemProps)

/** An option that is on or off: `checked` / `defaultChecked` / `onCheckedChange`. The menu stays open unless `closeOnSelect`. */
export function GlassMenuCheckboxItem({ children, className = '', ...rest }: GlassMenuCheckboxItemProps)

/** Radio items that share one value: `value` / `defaultValue` / `onValueChange`. */
export function GlassMenuRadioGroup({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof MenuRadioGroup>, 'className' | 'render'>)

/** One choice in a GlassMenuRadioGroup. */
export function GlassMenuRadioItem({ children, className = '', ...rest }: GlassMenuRadioItemProps)

/** Items that belong together, named by a GlassMenuLabel inside. */
export function GlassMenuGroup({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof MenuGroup>, 'className' | 'render'>)

/** The quiet heading of a group. */
export function GlassMenuLabel({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof MenuGroupLabel>, 'className' | 'render'>)

/** The keys of an item's shortcut, at its end: `⌘S`. */
export function GlassMenuShortcut({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof MenuShortcut>, 'className' | 'render'>)

/** A hairline between items. */
export function GlassMenuSeparator({ className = '' }: { className?: string })

/** A submenu: a GlassMenuSubTrigger and a GlassMenuSubContent, inside a menu's content. */
export function GlassMenuSub(props: MenuSubProps)

/** The row that opens its submenu, on hover, a press or the arrow key. */
export function GlassMenuSubTrigger({ children, className = '', ...rest }: GlassMenuSubTriggerProps)

/** The submenu: a card of the same glass beside its row. It fades in where it lies, and out again. */
export function GlassMenuSubContent({ children, className = '', sideOffset = 14, alignOffset = -6, ...rest }: GlassMenuContentProps)

export default GlassMenu
```

### Upstream docs text

> A menu its button grows into: the button's own glass is thrown towards where the menu lies, below, above or beside it, swells into it and settles, and shrinks back into the button to close. With submenus, checkbox and radio items, groups and shortcuts.

> Demo: `src/docs/demos/glass-menu-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- A menu with structure: options that stay checked, one choice among a few, groups with a label, a submenu.
- A menu that must open to one side: above a bottom bar, beside a sidebar row.
- The three dots of a card or a row: a small round button that becomes its menu.

**Not for**

- A few plain actions out of a button or a Button Group: use Dropdown Menu.
- Picking a value that stays shown on the control: use Select.
- A short form or a note about one control: use Popover.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/menu.json
```

> The behaviour (keyboard, typeahead, focus, submenus, positioning, ARIA) comes from UI SDK, so Menu needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import {
  GlassMenu,
  GlassMenuContent,
  GlassMenuItem,
  GlassMenuSeparator,
  GlassMenuTrigger,
} from '@/components/liquid-glass/glass-menu'

<GlassMenu>
  <GlassMenuTrigger aria-label="More" className="w-12 px-0"><Ellipsis /></GlassMenuTrigger>
  <GlassMenuContent align="end">
    <GlassMenuItem onSelect={save}>Save to library</GlassMenuItem>
    <GlassMenuItem onSelect={share}>Share</GlassMenuItem>
    <GlassMenuSeparator />
    <GlassMenuItem destructive onSelect={remove}>Delete</GlassMenuItem>
  </GlassMenuContent>
</GlassMenu>
```

The button's glass is the menu. Pressed, its outline is thrown towards the menu as a pill and swells into it: the edge that faces the menu runs ahead on a spring of its own and the size follows on another, so the edge by the button is carried along behind the body, the glass lands a little past the menu and comes back to it, and only then takes the menu's own corners. The button's label goes at once, and the items come into focus under the glass a little larger than they are and settle to their size. The opening is the context menu of iOS 26, measured frame by frame on a recording and played over this menu's own time (`MENU` in `engine.ts`). While the menu is out the button is not there: it has become the menu. Closing, the glass shrinks back into the button, box to box, and a close turned round half way carries on from where it is, at the speed it has. The trigger wears Button's clear glass, so it needs something behind it to bend.

#### On any side

`side` on `GlassMenuContent` says where the menu lies (`bottom`, `top`, `left`, `right`) and `align` how it lines up with the button (`start`, `center`, `end`). The glass finds its own way there, and the menu flips to the other side when there is no room.

#### Four buttons, four sides

> Demo: `src/docs/demos/glass-menu-sides.tsx` (full source in `docs-full.md`)

#### Options, groups and shortcuts

`GlassMenuCheckboxItem` is an option that stays on or off, and `GlassMenuRadioItem`s in a `GlassMenuRadioGroup` share one value. Both keep the menu open, so several can be set in one visit. `GlassMenuGroup` with a `GlassMenuLabel` names a set of items. An item with a `shortcut` shows its keys through `GlassMenuShortcut`.

#### A view menu

> Demo: `src/docs/demos/glass-menu-options.tsx` (full source in `docs-full.md`)

#### Submenus

Put a `GlassMenuSub` among the items, with a `GlassMenuSubTrigger` and a `GlassMenuSubContent` inside. The row opens its submenu on hover, on a press and with the arrow key; the submenu is a card of the same glass that fades in beside its row. The menu at the top of the page has one.

```tsx
<GlassMenuContent>
  <GlassMenuItem>Share</GlassMenuItem>
  <GlassMenuSub>
    <GlassMenuSubTrigger>Move to</GlassMenuSubTrigger>
    <GlassMenuSubContent>
      <GlassMenuItem>Favourites</GlassMenuItem>
      <GlassMenuItem>Archive</GlassMenuItem>
    </GlassMenuSubContent>
  </GlassMenuSub>
</GlassMenuContent>
```

#### Out of a button group

Wrap a GlassButtonGroup and the content in the menu, and put the trigger on one of the group's items with `asChild`. The whole group's glass is then the one that grows into the menu, and the menu takes its colour.

```tsx
<GlassMenu>
  <GlassButtonGroup>
    <GlassMenuTrigger asChild>
      <GlassButtonGroupItem aria-label="More" className="px-0"><Ellipsis /></GlassButtonGroupItem>
    </GlassMenuTrigger>
  </GlassButtonGroup>
  <GlassMenuContent align="end">
    <GlassMenuItem>Mark as read</GlassMenuItem>
    <GlassMenuItem destructive>Delete</GlassMenuItem>
  </GlassMenuContent>
</GlassMenu>
```

#### The three dots of a toolbar

> Demo: `src/docs/demos/glass-button-group-basic.tsx` (full source in `docs-full.md`)

#### The motion on your own popup

Menu is built on `GlassPopup`: `useGlassPopup({ opening: 'grow' })` gives any control that opens a surface the same motion, with `GlassPopupAnchor` as the control's first child and `GlassPopupSurface` as the content's. Wrap the content's children in an element with `data-glass-list`. The numbers (the spring, which side leads, when the label goes and the content shows) are `MENU` in `engine.ts`.

> Speed: the preview above has a Default / Quick switch. Quick plays Emil Kowalski's timings; the default is the speed the glass was made with. Set it on one component with `tempo`, or for the whole page once with `setGlassTempo('quick')`; the prop wins over the page. Nothing extra to install.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `tempo` | `'default' \| 'quick'` | `'default'` | On `GlassMenu`: `quick`: it opens in 250 ms and closes in 200 (Emil Kowalski's timings), the same motion played faster. Left out: the page's tempo (`setGlassTempo`), else `default`, the speed it was made with. |
| `open / defaultOpen / onOpenChange` | `boolean / boolean / (open: boolean) => void` | — | On `GlassMenu`: control the menu yourself, or let it keep its own state. |
| `GlassMenuTrigger className` | `string` | — | The button is a pill 48px tall. `w-12 px-0` makes it round for a single icon (give it an `aria-label`). |
| `GlassMenuTrigger asChild` | `boolean` | `false` | Put the trigger on its single child (a `GlassButtonGroupItem`) instead of a glass button of its own: the group's glass grows into the menu. |
| `GlassMenuContent side` | `'bottom' \| 'top' \| 'left' \| 'right'` | `'bottom'` | Where the menu lies against its button. It flips when there is no room. |
| `GlassMenuContent align` | `'start' \| 'center' \| 'end'` | `'start'` | How the menu lines up with the button along that side. |
| `GlassMenuContent sideOffset` | `number` | `8` | The gap between the button and the menu, in px. |
| `GlassMenuItem onSelect` | `() => void` | — | Runs when the item is pressed; the menu then closes (`closeOnSelect={false}` keeps it open). |
| `GlassMenuItem destructive / disabled` | `boolean` | `false` | `destructive` paints the item red, for Delete. `disabled` dims it and the keyboard skips it. |
| `GlassMenuItem shortcut` | `string` | — | The item's keys, as `Mod+R`. Put a `GlassMenuShortcut` inside the item to show them. |
| `GlassMenuCheckboxItem value` | `string` | — | Names the option (required). |
| `GlassMenuCheckboxItem checked / defaultChecked / onCheckedChange` | `boolean / boolean / (checked: boolean) => void` | — | The option's state, yours or its own. A check shows at its end while it is on. |
| `GlassMenuRadioGroup value / defaultValue / onValueChange` | `string / string / (value: string) => void` | — | The one value its `GlassMenuRadioItem`s share; each item carries its own `value`. |
| `GlassMenuGroup / GlassMenuLabel` | `children` | — | A set of items and its quiet heading. |
| `GlassMenuSeparator` | `className` | — | A hairline between items. |
| `GlassMenuSub / GlassMenuSubTrigger / GlassMenuSubContent` | `children` | — | A submenu, the row that opens it and its card. `GlassMenuSubContent` takes `side`, `align` and `sideOffset` too. |

#### Accessibility

- A button with `aria-haspopup` that opens a `menu` of `menuitem`, `menuitemcheckbox` and `menuitemradio` rows (the WAI-ARIA menu button pattern).
- Arrow keys, Home and End move through the items, typing a letter jumps to a match, Enter or Space runs the item. The right arrow opens a submenu and the left arrow closes it. Escape closes the menu and returns focus to the button.
- The button is hidden while the menu is out, and still there for the keyboard and for screen readers: focus returns to it on close.
- An icon-only button needs an `aria-label`.
- With reduced motion the menu opens and closes at once. Without WebGL2 it is a plain frosted list.

Source: https://liquidglass.onemorethink.dev/docs/menu

---

## 15. GlassSearch — Find

- **What**: One field, several layers: they bud off as droplets when you wait, and answer together when you type.
- **Entry file**: `glass-search.tsx` (33279 B) — published
- **Import**: `import { GlassSearch, SEARCH_QUICK, SEARCH } from '@/components/liquid-glass/glass-search'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/search.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-layer.tsx`, `glass-search.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (0): —
- **Docs**: https://liquidglass.onemorethink.dev/docs/search

### Exported TypeScript (verbatim from `glass-search.tsx`)

```ts
export type GlassSearchItem = {
  /** Identifies the result inside its layer. */
  value: string
  /** The text shown, and what typing is matched against. */
  label: string
  /** A second, quieter line under the label. */
  description?: string
  /** Default: its layer's icon. */
  icon?: ReactNode
  /** More words typing matches. */
  keywords?: string[]
  disabled?: boolean
}

export type GlassSearchLayer = {
  value: string
  /** Names the layer: its droplet's and its chip's accessible name, and the chip's text. */
  label: string
  icon: ReactNode
  /** Results known up front. Typing ranks them. */
  items?: GlassSearchItem[]
  /**
   * Results that take a while: called with what was typed, and aborted when it changes. What it
   * resolves with joins the list when it arrives (it is not filtered again, only ranked).
   */
  search?: (query: string, signal: AbortSignal) => Promise<GlassSearchItem[]>
}

export type GlassSearchProps = {
  layers: GlassSearchLayer[]
  /** The field's accessible name. */
  label: string
  placeholder?: string
  /** Runs when a result is chosen: Enter on the highlighted one, or a press. Return a promise and the result stays pending until it settles; then the field empties. */
  onAction?: (item: GlassSearchItem, layer: GlassSearchLayer) => unknown
  onQueryChange?: (query: string) => void
  /** The layer the field looks in alone at first (its `value`). Default: every layer. */
  defaultLayer?: string | null
  onLayerChange?: (layer: string | null) => void
  /** How long the empty field waits, under focus or the pointer, before its layers bud off, in ms. Default 2000. */
  layersAfter?: number
  /** Play the field's arrival when it mounts: it comes in a little large, out of a blur. For a field that is summoned. Default `false`. */
  arrive?: boolean
  /** Shown when nothing matches. */
  empty?: ReactNode
  /** The most results listed at once. Default 50. */
  limit?: number
  /** Glass look. Default `clear`: frosts and bends what is behind. `tinted` takes the field's own `bg-*` class. */
  material?: GlassMaterial
  /** Clear glass: how much tint covers the backdrop (0–1, default 0.74). */
  tint?: number
  /** Clear glass: how much the backdrop is frosted, in px like CSS `blur()` (default 3.5). */
  blur?: number
  /** Fine-tuning of the glass (see GlassOptics). */
  optics?: GlassOptics
  /** `quick`: the field grows into its results in 250 ms and shuts in 200 (Emil Kowalski's timings), not about 640 ms and 1.6 s. Default: the page's tempo (`setGlassTempo`), else `default`. */
  tempo?: GlassTempo
  /** Sizes the field: its width is yours (`w-96`, `w-full max-w-xl`). */
  className?: string
}

/**
 * The field's own timing and measures, read on every render (the droplets' motion itself is the
 * engine's: BUD and SPRINGS.bud* in engine.ts). These values are the look: do not tune them casually.
 */
/**
 * The quick tempo (`tempo="quick"`, GlassTempo in engine.ts): Emil Kowalski's time for a list that
 * opens. Critically damped, the field is within 2% of its results by 250 ms and shut by 200 (about
 * 640 ms and 1.6 s by default); the text's room follows the droplets over 250 ms and 200.
 */
export const SEARCH_QUICK = {
  opening: { mass: 1, stiffness: 545, damping: 47 },
  closing: { mass: 1, stiffness: 841, damping: 58 },
  rowMs: 250,
  rowBackMs: 200,
}

export const SEARCH = {
  /** The gap between droplets, and between the field and the first one (px). */
  gap: 8,
  /** The field keeps at least this much of itself (px) when its droplets are out: fewer come out of a narrow one. */
  bodyMin: 120,
  /**
   * The field growing into its results, and shutting over them: its height rides a spring with
   * some weight. More `mass` makes it slower to start and to stop (and, past what `damping`
   * holds, it swings past its place before it settles); more `stiffness` pulls it there harder;
   * more `damping` calms it. Shutting is the softer of the two, so an emptied field never snaps.
   */
  opening: { mass: 7, stiffness: 586, damping: 132 },
  closing: { mass: 4, stiffness: 307, damping: 132 },
  /** Typed in while its droplets are out, the field takes them back in first: it opens this much later (ms). */
  meltMs: 91,
  /** The text's own room follows the field's end: over this long as the droplets come out (ms), and this long as they go back in. */
  rowMs: 500,
  rowBackMs: 248,
  /**
   * A droplet's icon rides with its droplet and comes in as it lands: it begins to show once the
   * droplet is `iconFrom` of the way out (0–1) and is all there at `iconTo`. On the way it fades
   * up, grows from its own centre (from `iconScale` × its size) and clears out of `iconBlur` px
   * of blur. Each droplet has its own way out, so the icons come in order.
   */
  iconFrom: 0.7,
  iconTo: 0.99,
  iconScale: 0.4,
  iconBlur: 7,
  /** A placeholder too long for the field flows through it at this speed (px a second), its two copies this far apart (px). */
  flowSpeed: 44,
  flowGap: 40,
  /** With `arrive`: the field comes in over this long (ms), from this much larger (×). */
  arriveMs: 149,
  arriveScale: 1.1,
}

export function GlassSearch({
  layers,
  label,
  placeholder,
  onAction,
  onQueryChange,
  defaultLayer = null,
  onLayerChange,
  layersAfter = 2000,
  arrive = false,
  empty = 'No results',
  limit = 50,
  material = 'clear',
  tint = 0.74,
  blur = 3.5,
  optics,
  tempo,
  className = '',
}: GlassSearchProps)

export default GlassSearch
```

### Upstream docs text

> A search field that looks in several layers at once. Left empty, it lets its layers bud off its end as droplets; typed in, they melt back and the field grows down into its results.

> Demo: `src/docs/demos/glass-search-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- Finding one thing among several kinds of things from a single field: apps, files, people, actions.
- A command palette that lives on the page instead of in a dialog.
- Sources that answer at different speeds: each layer joins the list when it is ready.

**Not for**

- Picking a value for a form: use Select.
- A handful of known actions: use Menu or Dropdown Menu.
- Filtering one list of one kind of thing: a plain input does it. The layers are the point here.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/search.json
```

> The behaviour (the list, the highlight and arrow keys, Enter, the announcements, ARIA) comes from UI SDK's Command, so Search needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import { GlassSearch } from '@/components/liquid-glass/glass-search'

<GlassSearch
  label="Search"
  placeholder="Search"
  className="w-full max-w-md"
  onAction={(item, layer) => open(layer.value, item.value)}
  layers={[
    {
      value: 'apps',
      label: 'Apps',
      icon: <LayoutGrid />,
      items: [
        { value: 'notes', label: 'Notes' },
        { value: 'quran', label: 'Quran' },
      ],
    },
    {
      value: 'people',
      label: 'People',
      icon: <Users />,
      items: [{ value: 'muadh', label: 'Muadh ibn Jabal', description: 'Teacher of Yemen' }],
    },
  ]}
/>
```

Left empty under focus or the pointer for two seconds, the field pulls its end back and its layers come out of it as one string of droplets: small at first, growing as they spread, the nearest pinching off where it belongs, then each of the others letting go of the next. Their icons ride with them and, in order, fade up, grow from their centre and clear out of a blur as they land. Type, and the droplets melt back in one quick motion, the best match completes what you typed, and the field grows down into its results; empty it and the glass shuts over them from below, softly, on a spring with some weight. It is one body of glass from start to end, shaded for the height it has at rest, with a hairline of dark on its very edge. Its face is frosted and takes only a little of the kit's light; its rim keeps the light, which leans towards the pointer as it moves around the field, and its shadow is Card's. The glass is clear, so it needs something behind it to bend.

#### Layers

A layer is a kind of thing to look in. Give it `items` when you have them up front: typing ranks them (the start of the label first, then the start of a word, then anywhere, then `keywords`), without case or accents. Give it `search` when the answer takes a while: it is called with what was typed and aborted when that changes, and what it resolves with joins the list when it arrives. Layers that answered line up as chips above the results. Press a droplet or a chip and the field looks in that layer alone; it shows in the field, and Backspace in the empty field lets it go. Up to four layers bud off as droplets, as many as leave the field at least 120px to type in; any others show only as chips.

```tsx
const layers: GlassSearchLayer[] = [
  // Known up front: ranked as you type.
  { value: 'apps', label: 'Apps', icon: <LayoutGrid />, items: apps },
  // Takes a while: joins the list when it resolves.
  {
    value: 'files',
    label: 'Files',
    icon: <Folder />,
    search: async (query, signal) => {
      const response = await fetch(`/api/files?q=${encodeURIComponent(query)}`, { signal })
      return response.json()
    },
  },
]
```

> Speed: the preview above has a Default / Quick switch. Quick plays Emil Kowalski's timings; the default is the speed the glass was made with. Set it on one component with `tempo`, or for the whole page once with `setGlassTempo('quick')`; the prop wins over the page. Nothing extra to install.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `tempo` | `'default' \| 'quick'` | `'default'` | On `GlassSearch`: `quick`: it opens in 250 ms and closes in 200 (Emil Kowalski's timings), the same motion played faster. Left out: the page's tempo (`setGlassTempo`), else `default`, the speed it was made with. |
| `layers` | `GlassSearchLayer[]` | — | What the field looks in, in order: `{ value, label, icon, items?, search? }`. |
| `layers[].items` | `{ value: string; label: string; description?: string; icon?: ReactNode; keywords?: string[]; disabled?: boolean }[]` | — | Results known up front. Typing ranks them. |
| `layers[].search` | `(query: string, signal: AbortSignal) => Promise<GlassSearchItem[]>` | — | Results that take a while. Aborted when the text changes; what it resolves with is ranked, not filtered again. |
| `label` | `string` | — | The field's accessible name. |
| `placeholder` | `string` | — | Shown while the field is empty. One too long for the field flows through it without end, as a marquee does. |
| `onAction` | `(item, layer) => unknown` | — | Called when a result is chosen (Enter or a press). Return a promise to keep the result pending. Success clears the field unless you have started another search. |
| `onQueryChange` | `(query: string) => void` | — | Called with the text as it changes. |
| `defaultLayer` | `string \| null` | `null` | The layer the field looks in alone at first. `null` = every layer. |
| `onLayerChange` | `(layer: string \| null) => void` | — | Called when one layer is chosen or let go. |
| `layersAfter` | `number` | `2000` | How long the empty field waits, under focus or the pointer, before its layers bud off (ms). |
| `arrive` | `boolean` | `false` | Play the field's arrival when it mounts: it comes in a little large, out of a blur. For a field that is summoned, in a dialog or on a shortcut. |
| `empty` | `ReactNode` | `'No results'` | Shown when nothing matches. Write it in the page's language. |
| `limit` | `number` | `50` | The most results listed at once. |
| `material` | `'clear' \| 'tinted'` | `'clear'` | Clear glass frosts and bends what is behind; tinted takes the colour of your own `bg-*` class. |
| `tint` | `number` | `0.74` | Clear glass: how much tint covers the backdrop (0–1). |
| `blur` | `number` | `3.5` | Clear glass: how much the backdrop is frosted, in px. |
| `className` | `string` | — | Sizes the field; it is 20rem wide by default and always 48px tall at rest. |

#### Accessibility

- A `combobox` text field that controls a `listbox` (UI SDK's Command): focus stays in the field while the arrow keys move the highlight, and result counts are announced after typing pauses.
- Enter runs the highlighted result. Tab or the right arrow at the end of the text takes the completion. Escape empties the field, then lets the chosen layer go; Backspace in the empty field does the same.
- Droplets and chips are buttons named by their layer's `label`. The droplets leave the tab order while they are melted in.
- With reduced motion the droplets and the results appear at once, with no budding or growth.
- Without WebGL2 it is a plain frosted field with round buttons at its end.

Source: https://liquidglass.onemorethink.dev/docs/search

---

## 16. GlassInput — Type

- **What**: A field whose clear button is a droplet of it: out while there is text, melted in when there is none.
- **Entry file**: `glass-input.tsx` (22162 B) — published
- **Import**: `import { GlassInput, GlassInputError, INPUT_SHAKE, INPUT_ERROR } from '@/components/liquid-glass/glass-input'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/input.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-input.tsx`, `glass-layer.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (0): —
- **Docs**: https://liquidglass.onemorethink.dev/docs/input

### Exported TypeScript (verbatim from `glass-input.tsx`)

```ts
export type GlassInputSize = 'sm' | 'md' | 'lg'

export type GlassInputProps = {
  /** 32, 40 or 48 px tall. Default `md`. */
  size?: GlassInputSize
  /** Inside the glass, before the text: an icon, or text such as `https://`. Not part of the value. */
  start?: ReactNode
  /** Inside the glass, after the text (before the droplet): an icon, or text such as `.com`. */
  end?: ReactNode
  /** A clear button that pinches off the field's end as a droplet while there is text. Default `true`. */
  clearable?: boolean
  /** The clear button's accessible name. Write it in the page's language. Default `'Clear'`. */
  clearLabel?: string
  /** Shake from side to side when the value fails its check (a submit, or a Field's `invalid`); inside a Field the whole Field shakes, its label and message too. Default `true`. */
  shake?: boolean
  /** Glass look. Default `clear`: frosts and bends what is behind. `tinted` takes the field's own `bg-*` class. */
  material?: GlassMaterial
  /** Clear glass: how much tint covers the backdrop (0–1, default 0.74, as Search's). */
  tint?: number
  /** Clear glass: how much the backdrop is frosted, in px like CSS `blur()` (default 3.5, as Search's). */
  blur?: number
  /** Fine-tuning of the glass (see GlassOptics). */
  optics?: GlassOptics
  /** On the glass: its width (`w-80`, `w-full`; 18rem by default) and, for tinted glass, its `bg-*`. */
  className?: string
  /** On the native input inside. */
  inputClassName?: string
} & Omit<ComponentProps<typeof Input>, 'className' | 'size' | 'render'>

/**
 * The shake of a value that fails its check: these steps of `translateX` (px) in this long (ms),
 * each step on this curve (motion's easeIn). Lué Studio's numbers: do not tune them casually.
 */
export const INPUT_SHAKE = { x: [0, -2, 2, -2, 2, 0], ms: 200, ease: 'cubic-bezier(.42,0,1,1)' }

/**
 * GlassInputError's pill. It comes in from `from` on a spring (motion's `bounce` and
 * `visualDuration`), stays `hideAfter` ms, and goes to `leave` in `leave.ms` on `leave.ease`
 * (motion's easeOut). Lué Studio's numbers: do not tune them casually.
 */
export const INPUT_ERROR = {
  from: { y: 20, scale: 0.9, blur: 4 },
  spring: { bounce: 0.2, visualDuration: 0.2 },
  hideAfter: 2000,
  leave: { y: -20, scale: 1.4, blur: 12, ms: 300, ease: 'cubic-bezier(0,0,.58,1)' },
}

export function GlassInput({
  size = 'md',
  start,
  end,
  clearable = true,
  clearLabel = 'Clear',
  shake = true,
  material = 'clear',
  tint = 0.74,
  blur = 3.5,
  optics,
  className = '',
  inputClassName = '',
  controller,
  value,
  defaultValue,
  onValueChange,
  disabled,
  readOnly,
  ...rest
}: GlassInputProps)

export type GlassInputErrorProps = {
  /** The message. Write it in the page's language. */
  children: ReactNode
  /** When it shows, as UI SDK's FieldError takes it: a validity flag (`'valueMissing'`, `'typeMismatch'`…), `true` for an error of your own (with the Field's `invalid`), or left out for any problem. */
  match?: ComponentProps<typeof FieldError>['match']
  /** How long the pill stays before it goes up and out, in ms; `0` keeps it while the value is wrong. The message stays for screen readers either way. Default 2000. */
  hideAfter?: number
  /** Called with `true` as a pill comes in and `false` as the last one starts to go, on the same frame: the pill takes no room, so this is how what is below it makes room (a button under the field moves down). */
  onShownChange?: (shown: boolean) => void
  /** On the pill: its colours, say. */
  className?: string
}

/**
 * The message of a GlassInput that failed its check, as a pill under the field. Put it right
 * after the GlassInput inside UI SDK's Field: it takes no room of its own (the pill floats over
 * what is below, as a tooltip does), and the Field decides when it shows.
 */
export function GlassInputError({ children, match, hideAfter = INPUT_ERROR.hideAfter, onShownChange, className = '' }: GlassInputErrorProps)

export default GlassInput
```

### Upstream docs text

> A text field of frosted glass. Type in it and its clear button pinches off its end as a droplet; clear it and the droplet melts back in. A value that fails its check shakes the field, and its message rises in under it.

> Demo: `src/docs/demos/glass-input-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- Short text in a form: a name, an email address, a website, a code.
- A value someone types once and gets right: a username, a coupon, a reference number.
- Text with fixed words around it (`https://`, `.com`, a unit) that are not part of the value.

**Not for**

- Looking in several kinds of things at once, with results: use Search.
- Choosing from a known list: use Select.
- Long text over several lines: a textarea.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/input.json
```

> The behaviour (the native field, the form it is in, UI SDK's Field and its label and errors, and the reason each change is made) comes from UI SDK's Input, so Input needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import { Field, FieldLabel } from '@ui-sdk/react/field'
import { GlassInput, GlassInputError } from '@/components/liquid-glass/glass-input'

<form onSubmit={subscribe}>
  <Field name="email">
    <FieldLabel>Email</FieldLabel>
    <GlassInput type="email" required autoComplete="email" placeholder="you@example.com" clearLabel="Clear email" />
    <GlassInputError match="valueMissing">Enter your email address.</GlassInputError>
    <GlassInputError match="typeMismatch">Enter a valid email address.</GlassInputError>
  </Field>
  <GlassButton type="submit">Subscribe</GlassButton>
</form>
```

Empty, the field is one body of glass. Type, and its clear button pinches off the field's end as a droplet, the body pulling back to make room, and its cross comes in out of a blur once the droplet is out. Press it and the text goes, the caret stays in the field, and the droplet melts back in. The field is a surface: it holds still under the pointer, a press lights it where it lands, and placing the caret melts nothing. Its glass is Search's field glass, frosted, with a hairline of dark on its very edge and Card's shadow, so a field and a search field side by side are one material. It is clear, so it needs something behind it to bend.

#### Validation

Submit a form with a value that fails its check (`required`, `type="email"`, `pattern`…) and the field shakes from side to side, two pixels each way in 200 ms (inside a Field the whole Field does, its label with it), while its message rises in under it as a pill: from a little below, a little small and blurred, on a spring that just passes its place. Two seconds later the pill goes up, grows and blurs away; submit again and a new one comes in as the old one leaves. The field also shakes when your code marks it invalid (the Field's `invalid`). `GlassInputError` is UI SDK's FieldError: put it right after the GlassInput inside the Field, one per message, with the same `match`. It takes no room of its own (the pill floats over what is below it), and the message stays for screen readers after the pill has gone; `hideAfter={0}` keeps the pill too. The shake and the pill are Lué Studio's contact form (lue.studio/contact), taken from its code and checked frame by frame against a recording of it.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | 32, 40 or 48 px tall. |
| `start` | `ReactNode` | — | Inside the glass, before the text: an icon, or text such as `https://`. Not part of the value. |
| `end` | `ReactNode` | — | Inside the glass, after the text and before the droplet. |
| `clearable` | `boolean` | `true` | A clear button that pinches off the field's end as a droplet while there is text. |
| `clearLabel` | `string` | `'Clear'` | The clear button's accessible name. Write it in the page's language. |
| `shake` | `boolean` | `true` | Shake from side to side when the value fails its check: on a submit, and when the Field marks it invalid. Inside a Field the whole Field shakes, its label and its message too. |
| `value / defaultValue / onValueChange` | `UI SDK Input` | — | As on UI SDK's Input: the value, for a controlled field, or the one it starts with; and the change, with its reason (`input-change`, `clear-press`, `reset`, `imperative`). `details.cancel()` keeps the text as it was. |
| `controller` | `InputController` | — | From `createInputController()` of `@ui-sdk/react/input`: reads, writes, clears and focuses the field from anywhere. |
| `material` | `'clear' \| 'tinted'` | `'clear'` | Clear glass frosts and bends what is behind; tinted takes the colour of your own `bg-*` class. |
| `tint` | `number` | `0.74` | Clear glass: how much tint covers the backdrop (0–1). |
| `blur` | `number` | `3.5` | Clear glass: how much the backdrop is frosted, in px. |
| `className` | `string` | — | On the glass: its width (18rem by default) and, for tinted glass, its `bg-*`. |
| `inputClassName` | `string` | — | On the native input inside. |
| `GlassInputError match` | `ValidityKey \| boolean` | — | When the message shows, as on UI SDK's FieldError: a validity flag (`'valueMissing'`, `'typeMismatch'`…), `true` for an error of your own, or left out for any problem. |
| `GlassInputError hideAfter` | `number` | `2000` | How long the pill stays before it goes up and out (ms); `0` keeps it while the value is wrong. The message stays for screen readers either way. |
| `GlassInputError onShownChange` | `(shown: boolean) => void` | `—` | Called with `true` as the pill comes in and `false` as it starts to go, on the same frame. The pill takes no room, so this is how what is below makes room for it: the example moves its button down on a phone. |
| `…` | `input props` | — | Every native input prop goes to the input: `type`, `name`, `placeholder`, `autoComplete`, `required`, `pattern`, `disabled`, `readOnly`… |

#### Accessibility

- A native `<input>`: text editing, selection, autocomplete and the form behave as they always do. Name it with a Field's label or `aria-label`.
- The clear button is a button named by `clearLabel`. It is in the tab order only while there is text; pressing it empties the field, reports `clear-press` and puts the caret back.
- Inside a Field, an invalid value marks the input `aria-invalid` and the Field's errors describe it.
- A failed check marks the input `aria-invalid`, describes it with the message (UI SDK's FieldError) and moves the focus to it. The pill is a picture of that message, hidden from screen readers, and the message stays after the pill has gone.
- With reduced motion the cross and the pill fade in and out, and the field does not shake; the droplet's own motion is the engine's, which reduced motion stills.
- Without WebGL2 it is a plain frosted field with a clear button at its end.

Source: https://liquidglass.onemorethink.dev/docs/input

---

## 17. GlassDialog — Rise

- **What**: A pane of glass rises over the whole page, which dims and waits behind it.
- **Entry file**: `glass-dialog.tsx` (16958 B) — published
- **Import**: `import { GlassDialog, GlassDialogTrigger, GlassDialogContent, GlassDialogIcon, GlassDialogTitle, GlassDialogDescription, GlassDialogFooter, GlassDialogClose } from '@/components/liquid-glass/glass-dialog'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/dialog.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-button.tsx`, `glass-card.tsx`, `glass-dialog.tsx`, `glass-layer.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (3): `glass-dialog-stack`, `glass-dialog-alert`, `glass-dialog-inline`
- **Docs**: https://liquidglass.onemorethink.dev/docs/dialog

### Exported TypeScript (verbatim from `glass-dialog.tsx`)

```ts
export { createAlertDialogController, createConfirm } from '@ui-sdk/react/alert-dialog'

export { createDialogController } from '@ui-sdk/react/dialog'

/**
 * The dialog is always a pane in the middle: a sheet is another component's motion.
 * `alert` makes it an alert dialog: always modal, a press outside does not close it, and its
 * controller is `createAlertDialogController()` or the `controller` of a `createConfirm()`.
 */
export type GlassDialogProps = (Omit<DialogProps, 'presentation'> & { alert?: false }) | (AlertDialogProps & { alert: true })

export type GlassDialogTriggerProps = {
  children?: ReactNode
  /** Render the trigger on the single child element (your own button, a GlassButtonGroupItem) instead of a GlassButton. */
  asChild?: boolean
  className?: string
} & Pick<GlassButtonProps, 'material' | 'size' | 'icon' | 'iconPosition' | 'tint' | 'pull'> &
  Omit<ComponentProps<typeof DialogTrigger>, 'children' | 'className' | 'render'>

export type GlassDialogContentProps = {
  children?: ReactNode
  className?: string
  /** How dark the page goes behind the dialog, 0–1 (default 0.3). `0` leaves it as it is, and so does `modal={false}`. */
  dim?: number
  /** The pane's glass: how much tint covers the page (0–1, default 0.6: white on a light page, black on a dark one). */
  tint?: number
  /** The pane's glass: how much the page is frosted, in px like CSS `blur()` (default 10.25). */
  blur?: number
} & Pick<GlassCardProps, 'optics'> &
  Omit<ComponentProps<typeof DialogContent>, 'children' | 'className' | 'render'>

export type GlassDialogCloseProps = {
  /**
   * `quiet`: a soft button in the pane's own tone (Cancel, and every other answer). `solid`: the
   * main action, in Apple's blue. `destructive`: Apple's red, in words on the soft button, for an
   * answer that destroys something the visitor did not set out to destroy ("Don't Save"). When
   * they did choose it (Empty Trash), the answer that confirms it is `solid`.
   */
  variant?: 'quiet' | 'solid' | 'destructive'
  className?: string
} & Omit<ComponentProps<typeof DialogClose>, 'className' | 'render'>

export function GlassDialog(props: GlassDialogProps)

/** The button that opens the dialog: a GlassButton, with its props. Outside the dialog, connect it with `controller`. */
export function GlassDialogTrigger({ children, asChild = false, className, material, size, icon, iconPosition, tint, pull, ...rest }: GlassDialogTriggerProps)

/**
 * The pane, in the middle of the page (of its frame with `inline`), and the dim behind it.
 * 28rem wide at most (20rem for an alert); it is never a scroll box itself (the glass is drawn a little past its
 * edge), so long content scrolls in an element of its own inside (`min-h-0 overflow-y-auto`).
 */
export function GlassDialogContent({ children, className = '', dim = DIM, tint = TINT, blur = BLUR, optics, inline = false, onKeyDown, ...rest }: GlassDialogContentProps)

/**
 * An icon over the title, at its leading edge, as a Mac shows the app's icon in an alert: your
 * app's mark, or a symbol of what the alert is about. A caution sign is for the rare alert that
 * may lose something unexpectedly; used everywhere it stops meaning anything.
 */
export function GlassDialogIcon({ className = '', ...rest }: { className?: string } & Omit<HTMLAttributes<HTMLDivElement>, 'className'>)

/**
 * Names the dialog (an `h2`): what happened, in two lines at most. A whole sentence ends in its
 * mark ("Empty the trash?"); a fragment does not ("Rename Board").
 */
export function GlassDialogTitle({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof DialogTitle>, 'className' | 'render'>)

/** Says what the title cannot (a `p`): short, in whole sentences, and only when it adds something. */
export function GlassDialogDescription({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof DialogDescription>, 'className' | 'render'>)

/**
 * The answers, at the end of the pane, no more than three. Write them in the order of a row:
 * Cancel first, the main action last. One or two sit side by side, one width each, the main one
 * trailing; two that do not fit, or three, stack, the main one on top and Cancel at the bottom.
 * `stack` stacks them always, `stack={false}` keeps three in a row.
 */
export function GlassDialogFooter({ className = '', stack, children, ...rest }: { className?: string; stack?: boolean } & Omit<HTMLAttributes<HTMLDivElement>, 'className'>)

/**
 * A button that closes the dialog; `onClick` runs as it does. Its `value` is reported as the
 * `returnValue` of `onOpenChange`, and an `action` that returns a Promise keeps the dialog open until it settles.
 * With `type="submit"` inside a `<form method="dialog">` it submits the form instead, and the
 * form closes the dialog once it is valid.
 */
export function GlassDialogClose({ variant = 'quiet', className = '', type, action, ...rest }: GlassDialogCloseProps)

export default GlassDialog
```

### Upstream docs text

> A pane of glass that rises over the whole page: the page dims and waits, the pane comes up in the middle of the screen in Card's frosted glass, a little past its size, then settled, and keeps the focus until it is closed.

> Demo: `src/docs/demos/glass-dialog-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- A task the rest of the page should wait for: renaming something, a short form, a choice that needs a sentence of context.
- Something that can be opened from anywhere: a menu item, a keyboard shortcut, your own code. It belongs to the page, not to one button.

**Not for**

- A little more about one control: use Popover, which comes out of its button and leaves the page usable.
- A list of actions: use Menu or Dropdown Menu. Picking a value: use Select.
- News that asks nothing of the visitor (saved, copied): do not take the page away for it.
- Asking before something common that can be undone (moving a file to the trash), or anything as the page loads: ask only before what cannot be taken back.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/dialog.json
```

> The behaviour (the top layer, the inert page, the focus trap, Escape, the outside press, forms, ARIA) comes from UI SDK, so Dialog needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import {
  GlassDialog,
  GlassDialogClose,
  GlassDialogContent,
  GlassDialogDescription,
  GlassDialogFooter,
  GlassDialogTitle,
  GlassDialogTrigger,
} from '@/components/liquid-glass/glass-dialog'

<GlassDialog>
  <GlassDialogTrigger>Archive</GlassDialogTrigger>
  <GlassDialogContent>
    <GlassDialogTitle>Archive this board?</GlassDialogTitle>
    <GlassDialogDescription>It leaves the sidebar. You can bring it back from Settings.</GlassDialogDescription>
    <GlassDialogFooter>
      <GlassDialogClose>Cancel</GlassDialogClose>
      <GlassDialogClose variant="solid" onClick={archive}>Archive</GlassDialogClose>
    </GlassDialogFooter>
  </GlassDialogContent>
</GlassDialog>
```

The page dims and stops answering, and the pane comes up in the middle of the screen: it fades up as it grows from a little under its size, lands a little past it and settles. It wears the glass of every surface that opens over the page (a Popover, a Menu, the list of a Select), tuned so that what is on the pane reads over a page of text: a 60% tint (white, or black on a dark page), a 10 px frost in place of Card's 3, and a rim that bends the page it covers, close to the edge. It takes Card's `tint`, `blur` and `optics`, and its text follows the tone of the glass. It only fades and grows about its own middle and never slides, so the page the glass shows is the page behind it at every moment. Closing is quicker than opening: the pane sinks a little and goes, and the dim lifts with it. A press on a Close part lights the pane where it lands. The trigger is a GlassButton and takes its props (`material`, `size`, `icon`); `asChild` puts it on an element of your own.

#### Inside the pane

The pane is laid out as Apple lays out an alert in its Human Interface Guidelines. The title and the message lead, 22 px in from the edge; the buttons sit closer to it, 14 px, as capsules a finger can find (48 px). One or two buttons share the row in one width, the main action trailing; three, or two whose words do not fit side by side, stack, the main action on top and Cancel at the bottom. Write them in the order of a row, Cancel first: the footer turns them over when it stacks (`stack` stacks them always). The pane's corners are the buttons' corners grown by the space around them (14 + 24 = 38 px), so the two curves run together. An alert is narrower than a dialog: 20rem, the width of an alert on a phone, where a dialog keeps 28rem for a form. `GlassDialogIcon` puts an icon over the title, as a Mac shows the app's icon in an alert. The main action is Apple's blue and a destructive answer Apple's red, each with its dark-mode value. Command-Period closes the pane, as Escape does.

- The title says what happened, in two lines at most, never just "Error". A whole sentence ends in its mark ("Empty the trash?"); a fragment takes a capital on each word and no mark ("Rename Board").
- The message is there only when it adds something: short, in whole sentences. It does not explain the buttons; their words should.
- Three answers at most, each a verb or two for what it does ("Empty Trash", "Save"), never "Yes" or "No", and "OK" only when the pane only informs. The way out is always called "Cancel", and it is never the main action.
- `variant="destructive"` is for an answer that destroys what the visitor did not set out to destroy ("Don't Save" when they only closed a draft). When they chose it (Empty Trash), the answer that confirms it is the main action, `solid`, and Cancel is always there beside a destructive one.
- An alert that comes back every time can offer to stop asking: a checkbox ("Don't ask again") above the buttons.

#### Three answers, stacked

> Demo: `src/docs/demos/glass-dialog-stack.tsx` (full source in `docs-full.md`)

#### Forms

Put a `<form method="dialog">` in the pane and give the main action `type="submit"`: the form closes the dialog when it is submitted, and only once it is valid, so Enter in a field saves. The submit button's `value` comes back as `details.returnValue` in `onOpenChange`. Focus starts in the first field with its text selected; `initialFocus` on the content picks another place. The example at the top of the page is such a form.

```tsx
<GlassDialogContent>
  <GlassDialogTitle>Rename Board</GlassDialogTitle>
  <form method="dialog" onSubmit={(event) => rename(new FormData(event.currentTarget))}>
    <input name="name" required defaultValue={name} />
    <GlassDialogFooter>
      <GlassDialogClose>Cancel</GlassDialogClose>
      <GlassDialogClose type="submit" variant="solid">Save</GlassDialogClose>
    </GlassDialogFooter>
  </form>
</GlassDialogContent>
```

#### Opening it yourself

A dialog does not need a trigger. Control it with `open` and `onOpenChange`, or create a controller and open it from anywhere: a menu item, a row of a table, your own code. `controller.open()` returns a Promise that resolves when the dialog closes, with the reason and the `returnValue`. Focus goes back to wherever it was before the dialog opened.

```tsx
import { createDialogController, GlassDialog, GlassDialogContent } from '@/components/liquid-glass/glass-dialog'

const [rename] = useState(() => createDialogController())

<GlassMenu>
  <GlassMenuTrigger aria-label="More" className="w-12 px-0"><Ellipsis /></GlassMenuTrigger>
  <GlassMenuContent>
    <GlassMenuItem onSelect={() => rename.open()}>Rename…</GlassMenuItem>
  </GlassMenuContent>
</GlassMenu>

<GlassDialog controller={rename}>
  <GlassDialogContent>…</GlassDialogContent>
</GlassDialog>
```

#### A question that must be answered

`alert` on `GlassDialog` makes it an alert dialog, for a question the visitor has to answer before anything happens: deleting something, leaving unsaved work. It is the same pane in the same glass. What changes is how it is left: a press outside does not close it, focus starts on the first Close part, so put the answer that loses nothing first, and screen readers hear it as an `alertdialog`. Escape still closes it, as that first answer would. `variant="destructive"` writes the Close part that destroys something in red.

#### Empty the trash?

> Demo: `src/docs/demos/glass-dialog-alert.tsx` (full source in `docs-full.md`)

To ask from code, create the question once with `createConfirm()`, give its `controller` to the dialog and `value="confirm"` to the Close part that agrees. Calling it opens the dialog and returns a Promise of the answer: `true` for that part, `false` for every other way out. Questions asked while one is open wait their turn.

```tsx
import { createConfirm, GlassDialog, GlassDialogClose, GlassDialogContent, GlassDialogFooter, GlassDialogTitle } from '@/components/liquid-glass/glass-dialog'

const [ask] = useState(() => createConfirm())

async function remove() {
  if (await ask()) await deleteBoard()
}

<GlassDialog alert controller={ask.controller}>
  <GlassDialogContent>
    <GlassDialogTitle>Delete this board?</GlassDialogTitle>
    <GlassDialogFooter>
      <GlassDialogClose>Cancel</GlassDialogClose>
      <GlassDialogClose variant="destructive" value="confirm">Delete</GlassDialogClose>
    </GlassDialogFooter>
  </GlassDialogContent>
</GlassDialog>
```

#### Inside a frame

`inline` on `GlassDialogContent` keeps the pane and its dim inside the positioned box around the dialog instead of over the page: an app preview, a panel, a card. Pair it with `modal="trap-focus"`, which keeps Tab inside the pane and leaves the page around the frame usable.

#### An album in its own frame

> Demo: `src/docs/demos/glass-dialog-inline.tsx` (full source in `docs-full.md`)

#### Long content

The pane is never a scroll box itself: the glass is drawn a little past its edge, and a scroll box would cut it. It is a column no taller than the screen, so give the part that should scroll `min-h-0 overflow-y-auto` and keep the title and the actions outside it.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `open / defaultOpen / onOpenChange` | `boolean / boolean / (open: boolean, details) => void` | — | On `GlassDialog`: control the dialog yourself, or let it keep its own state. `details.reason` says why it changed and `details.returnValue` what closed it. |
| `alert` | `boolean` | `false` | An alert dialog: always modal, a press outside does not close it, focus starts on the first Close part, and its role is `alertdialog`. Its controller comes from `createAlertDialogController()` or `createConfirm()`. |
| `modal` | `boolean \| 'trap-focus'` | `true` | `true`: the page is inert and does not scroll. `trap-focus`: Tab stays in the pane, the page still scrolls and takes presses. `false`: a pane beside the page, with no dim. |
| `dismissible` | `boolean` | `true` | Whether Escape and a press outside close it. `false` while a form has unsaved changes; `onDismissAttempt` then tells you someone tried. |
| `controller` | `DialogController` | — | From `createDialogController()`: opens and closes the dialog from anywhere, and connects triggers outside it. |
| `GlassDialogTrigger material / size / icon / iconPosition / tint / pull` | `GlassButton props` | — | The trigger is a GlassButton: clear glass, `md`, by default. |
| `GlassDialogTrigger asChild` | `boolean` | `false` | Put the trigger on its single child (your own button, a `GlassButtonGroupItem`) instead of a GlassButton. |
| `GlassDialogTrigger shortcut` | `string` | — | Keys that open it, as `mod+k` (Command on Apple platforms, Control elsewhere). |
| `GlassDialogContent dim` | `number` | `0.3` | How dark the page goes behind the pane, 0–1. `0` leaves it as it is. |
| `GlassDialogContent tint / blur / optics` | `number / number / GlassOptics` | `0.6 / 10.25` | The pane's glass, as on Card: how much tint covers the page, how much it is frosted (px), and the fine-tuning. |
| `GlassDialogContent inline` | `boolean` | `false` | Keep the pane and its dim inside the positioned box around the dialog instead of over the page. |
| `GlassDialogContent initialFocus / finalFocus` | `string \| Element \| () => Element` | — | Where focus goes as it opens (default: the first focusable element) and after it closes (default: where it was). |
| `GlassDialogContent className` | `string` | — | Classes for the pane: `w-[min(28rem,calc(100%-2rem))]` (`20rem` for an alert), `rounded-[38px]`, `px-[22px] pt-[23px] pb-3.5`, `gap-4` by default. |
| `GlassDialogIcon` | `className` | — | An icon over the title, at its leading edge: your app's mark or a symbol of what the pane is about. |
| `GlassDialogTitle / GlassDialogDescription` | `className` | — | Name the dialog and say what it is for. |
| `GlassDialogFooter stack` | `boolean` | — | The answers, written Cancel first. One or two share the row in one width; three, or two that do not fit, stack with the main action on top. `true` stacks them always, `false` keeps three in a row. |
| `GlassDialogClose variant` | `'quiet' \| 'solid' \| 'destructive'` | `'quiet'` | A soft button in the pane's own tone (Cancel and every other answer), the main action in Apple's blue (systemBlue), or Apple's red (systemRed) in words on the soft button for an answer that destroys what the visitor did not set out to destroy. It closes the dialog; `onClick` runs as it does. |
| `GlassDialogClose type / value / action` | `'submit' / string / () => unknown` | — | `type="submit"` submits the `<form method="dialog">` around it. `value` is reported as the `returnValue`. An `action` that returns a Promise keeps the dialog open, and the button pending, until it settles. |

#### Accessibility

- A modal `dialog` (an `alertdialog` with `alert`) named by its title and described by its description: always give it a `GlassDialogTitle`.
- Focus moves into the pane as it opens and Tab stays inside it; the rest of the page is inert and does not scroll.
- Escape, a press outside and every Close part close it, and focus returns to the trigger, or to where it was. An alert dialog is not closed by a press outside.
- An icon-only trigger or Close part needs an `aria-label`.
- With reduced motion the pane only fades. Without WebGL2 it is a plain frosted panel.

Source: https://liquidglass.onemorethink.dev/docs/dialog

---

## 18. GlassAccordion — Expand

- **What**: A glass pill expands into a card while the others make room.
- **Entry file**: `glass-accordion.tsx` (45203 B) — published
- **Import**: `import { GlassAccordion, GlassAccordionList, GlassAccordionItem, GlassAccordionTrigger, GlassAccordionContent, GlassAccordionPrevious, GlassAccordionNext, GlassAccordionClose } from '@/components/liquid-glass/glass-accordion'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/accordion.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-accordion.tsx`, `glass-button.tsx`, `glass-layer.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (1): `glass-accordion-tiles`
- **Docs**: https://liquidglass.onemorethink.dev/docs/accordion

### Exported TypeScript (verbatim from `glass-accordion.tsx`)

```ts
export { createAccordionController }

export type GlassAccordionVariant = 'pills' | 'tiles'

export type GlassAccordionProps = {
  children?: ReactNode
  className?: string
  /** `pills` (default): pills that each open into a card. `tiles`: a block of tiles that part to let one open. */
  variant?: GlassAccordionVariant
  /** Tiles: whether the height goes a little past its size before it settles (default true). `false`: it settles without a bounce. */
  bounce?: boolean
  /** `quick`: a pill grows into its card in 300 ms and shrinks in 250, tiles part and close in 250 with a subtler bounce (Emil Kowalski's timings), not 450 ms and about 650. Default: the page's tempo (`setGlassTempo`), else `default`. */
  tempo?: GlassTempo
  /** The glass: how much tint covers the page (0–1, default 0.6: white on a light page, black on a dark one). */
  tint?: number
  /** The glass: how much the page is frosted, in px like CSS `blur()` (default 10.25). */
  blur?: number
  /** Fine-tuning of the glass: tint colour, the rim line, frost mix, bend. Merged over the accordion's own. */
  optics?: GlassOptics
} & Omit<ComponentProps<typeof Accordion>, 'children' | 'className' | 'render'>

export type GlassAccordionListProps = { children?: ReactNode; className?: string } & Omit<ComponentProps<'div'>, 'children' | 'className'>

export type GlassAccordionItemProps = { children?: ReactNode; className?: string } & Omit<ComponentProps<typeof AccordionItem>, 'children' | 'className' | 'render'>

export type GlassAccordionTriggerProps = { children?: ReactNode; className?: string } & Omit<ComponentProps<typeof AccordionTrigger>, 'children' | 'className' | 'render'>

export type GlassAccordionContentProps = { children?: ReactNode; className?: string } & Omit<ComponentProps<typeof AccordionPanel>, 'children' | 'className' | 'render'>

/** The up, down and close buttons. `children` replaces the icon. */
export type GlassAccordionControlProps = { children?: ReactNode; className?: string } & Omit<GlassButtonProps, 'children' | 'className' | 'disabled' | 'focusableWhenDisabled' | 'asChild'>

export function GlassAccordion({ children, className = '', variant = 'pills', bounce = true, tint = TINT, blur = BLUR, optics, tempo, controller: given, onKeyDown, ...options }: GlassAccordionProps)

/** The pills, one under the other, each as wide as its own label. (The tiles need no list.) */
export function GlassAccordionList({ children, className = '', ...rest }: GlassAccordionListProps)

/** One item: a trigger and the content it opens. `value` names it in the accordion's `value`. */
export function GlassAccordionItem({ children, className = '', style, value, ...rest }: GlassAccordionItemProps)

/**
 * The label: a button in a heading (an `h3`) that opens its item. A pill's carries a plus, and
 * goes while its card is open; a tile's carries an arrow that turns over, and closes the tile too.
 */
export function GlassAccordionTrigger({ children, className = '', ...rest }: GlassAccordionTriggerProps)

/**
 * The content. It leaves the page while closed; `keepMounted` keeps it, hidden, and
 * `hiddenUntilFound` lets find in page open it (both can be set on the accordion for all).
 * A card takes focus as it opens.
 */
export function GlassAccordionContent({ children, className = '', ...rest }: GlassAccordionContentProps)

/** Opens the item above the open one, without closing the card. Dimmed when there is none. */
export function GlassAccordionPrevious({ children, onClick, ...rest }: GlassAccordionControlProps)

/** Opens the item below the open one, without closing the card. Dimmed when there is none. */
export function GlassAccordionNext({ children, onClick, ...rest }: GlassAccordionControlProps)

/** Closes the open card, and focus returns to its pill. */
export function GlassAccordionClose({ children, onClick, ...rest }: GlassAccordionControlProps)

export default GlassAccordion
```

### Upstream docs text

> A list of glass pills that each open into a card: the pill grows in width and height into a card with its content while the others make room, and up and down buttons step from card to card. A block of tiles that part is its other form.

> Demo: `src/docs/demos/glass-accordion-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- A short list of things to look at one at a time, each with a few lines to say: the five pillars of Islam, the features of a product on a landing page, the steps of a tour beside a picture.
- Questions and answers, the sections of a settings page, the details of an order: use the tiles (`variant="tiles"`).

**Not for**

- Switching between views of the same thing, where one is always shown: use Tabs.
- Actions, or a value to pick: use Menu, Dropdown Menu or Select.
- Content everyone needs to read: do not hide it behind a press.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/accordion.json
```

> The behaviour (which items are open, the keyboard, the headings, ARIA, find in page) comes from UI SDK, so Accordion needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import {
  GlassAccordion,
  GlassAccordionClose,
  GlassAccordionContent,
  GlassAccordionItem,
  GlassAccordionList,
  GlassAccordionNext,
  GlassAccordionPrevious,
  GlassAccordionTrigger,
} from '@/components/liquid-glass/glass-accordion'

<GlassAccordion>
  <GlassAccordionPrevious />
  <GlassAccordionNext />

  <GlassAccordionList>
    <GlassAccordionItem value="salah">
      <GlassAccordionTrigger>Salah</GlassAccordionTrigger>
      <GlassAccordionContent>Five prayers a day, facing the Kaaba.</GlassAccordionContent>
    </GlassAccordionItem>
    <GlassAccordionItem value="sawm">
      <GlassAccordionTrigger>Sawm</GlassAccordionTrigger>
      <GlassAccordionContent>The fast of Ramadan, from dawn until sunset.</GlassAccordionContent>
    </GlassAccordionItem>
  </GlassAccordionList>

  <GlassAccordionClose />
</GlassAccordion>
```

Closed, every item is a pill as wide as its label. Press one and it grows into a card over 0.45 s (0.3 s with `tempo="quick"`, shrinking back in 0.25 s), width and height together, while the pills above and below make room. Its label leaves at once; the content arrives once the card has room for it, rising a little. Press another pill and the two change places. The motion is that of Chánh Đại's Apple Accordion (MIT), written on the engine's frame so each pill's glass is drawn at the size the pill has on that frame.

A card is closed by Escape, by `GlassAccordionClose`, or by opening another: its own label is gone while it is open. `GlassAccordionPrevious` and `GlassAccordionNext` open the item above or below without closing the card, and skip disabled items. The three buttons show only while a card is open and are yours to place, with classes; leave them out if you do not need them. The items go inside `GlassAccordionList`, and a card is at most 400 px wide and never wider than the accordion less 80 px. `value` and `onValueChange` say which card is open (a list, as UI SDK keeps it), to show something beside the list that goes with it.

The pills wear the glass of everything that opens over the page, Dialog's pane among them: a 60% tint (white, or black on a dark page), a 10 px frost and a rim that bends the page close to the edge. So put the accordion over something: a picture, a coloured section, a page of text. `tint`, `blur` and `optics` on `GlassAccordion` set your own, and the text follows the tone of the glass.

#### Tiles

#### A block of tiles that part (variant="tiles")

> Demo: `src/docs/demos/glass-accordion-tiles.tsx` (full source in `docs-full.md`)

`variant="tiles"` is the accordion for questions and answers. Its items are the accordion's own children, with no list and no buttons. Closed, the tiles lie against each other as one block: only its outer corners are round. Press a question and its tile steps 10 px away from its neighbours, all four of its corners round, and the corners that face it round with them. Its height opens on a spring that goes about a tenth past its size and settles; closing, it sinks as far under its rest height and comes back. The answer clears from a 2 px blur as it fades in. Pressing the open tile closes it, and `bounce={false}` lets the height settle without going past its size.

```tsx
<GlassAccordion variant="tiles" defaultValue={['hours']}>
  <GlassAccordionItem value="hours">
    <GlassAccordionTrigger>When does the fast begin and end?</GlassAccordionTrigger>
    <GlassAccordionContent>From dawn until sunset.</GlassAccordionContent>
  </GlassAccordionItem>
  <GlassAccordionItem value="fitr">
    <GlassAccordionTrigger>What is zakat al-fitr?</GlassAccordionTrigger>
    <GlassAccordionContent>A charity given before the Eid prayer.</GlassAccordionContent>
  </GlassAccordionItem>
</GlassAccordion>
```

#### More than one open

One item is open at a time. `multiple` lets several stay open: each pill is its own card, and each open tile stands apart. `collapsible={false}` keeps one item open at all times. `value` and `onValueChange` control it; the value is always a list of the open items.

```tsx
const [open, setOpen] = useState(['profile'])

<GlassAccordion variant="tiles" multiple value={open} onValueChange={setOpen}>
  <GlassAccordionItem value="profile">…</GlassAccordionItem>
  <GlassAccordionItem value="billing">…</GlassAccordionItem>
  <GlassAccordionItem value="team" disabled>…</GlassAccordionItem>
</GlassAccordion>
```

#### Content the page can find

Closed content leaves the page. `keepMounted` keeps it in the HTML, hidden, so a crawler that runs no script still reads it; `hiddenUntilFound` also lets the browser's find in page match its text, and the item opens when it does. Set either on `GlassAccordion` for every item, or on one `GlassAccordionContent`.

> Speed: the preview above has a Default / Quick switch. Quick plays Emil Kowalski's timings; the default is the speed the glass was made with. Set it on one component with `tempo`, or for the whole page once with `setGlassTempo('quick')`; the prop wins over the page. Nothing extra to install.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `tempo` | `'default' \| 'quick'` | `'default'` | On `GlassAccordion`: `quick`: a card opens in 0.3 s and closes in 0.25 instead of 0.45, and the tiles move on a stiffer spring (Emil Kowalski's timings). Left out: the page's tempo (`setGlassTempo`), else `default`, the speed it was made with. |
| `variant` | `'pills' \| 'tiles'` | `'pills'` | Pills that each open into a card, or a block of tiles that part to let one open. |
| `value / defaultValue / onValueChange` | `string[] / string[] / (value: string[], details) => void` | — | On `GlassAccordion`: the values of the open items. Control them yourself, or let the accordion keep its own state. |
| `multiple` | `boolean` | `false` | Whether several items can be open at once. |
| `collapsible` | `boolean` | `true` | Whether the open item can close. `false` keeps one open. |
| `disabled` | `boolean` | `false` | Stops every item from opening or closing. On `GlassAccordionItem`: that item. |
| `bounce` | `boolean` | `true` | Tiles: whether the height goes a little past its size before it settles. |
| `tint / blur / optics` | `number / number / GlassOptics` | `0.6 / 10.25` | The glass, as on Card: how much tint covers the page, how much it is frosted (px), and the fine-tuning. |
| `keepMounted / hiddenUntilFound` | `boolean` | `false` | Keep closed content in the page, hidden; let find in page open it. Also on `GlassAccordionContent`, for one item. |
| `controller` | `AccordionController` | — | From `createAccordionController()`: opens, closes and toggles items from anywhere (`open(value)`, `closeAll()`). |
| `GlassAccordionList className` | `string` | — | Pills: the column the items stand in (`flex flex-col items-start gap-3`). |
| `GlassAccordionItem value` | `string` | — | Names the item in the accordion's `value`; the up and down buttons step only to items that have one. `onOpenChange` runs before it opens or closes. |
| `GlassAccordionItem className` | `string` | — | Classes for the pill (its corners are 28 px; its size belongs to the motion) or for the tile (`px-6` by default; its 18 px corners and the 10 px around an open tile belong to the motion). |
| `GlassAccordionTrigger / GlassAccordionContent className` | `string` | — | Classes for the label (a pill's: `h-14 ps-3.5 pe-8 text-base font-medium`) and for the content (a card's: `p-7 text-base`). |
| `GlassAccordionPrevious / Next / Close` | `button props` | — | Pills: the kit's own `GlassButton`, as 36 px discs. `className` places them, `aria-label` names them in your language (default `Previous`, `Next`, `Close`), and `children` replaces the icon. |

#### Accessibility

- Every label is a `<button>` inside a heading (`h3`), with `aria-expanded` and `aria-controls`; its content is a `region` named by the label.
- Pills: focus moves into the card as it opens, and Escape or Close returns it to the pill. The up and down buttons keep focus, so pressing one again keeps stepping; at an end they are `aria-disabled`, not removed.
- Tiles: Tab moves from question to question; Enter and Space open and close.
- Closed content is out of the page, or hidden with `keepMounted`, so it is never read or focused while closed.
- With reduced motion a card or a tile takes its size at once and the content only fades. Without WebGL2 the pills and the tiles are plain frosted panels.

Source: https://liquidglass.onemorethink.dev/docs/accordion

---

## 19. GlassToaster — Arrive

- **What**: The page leans in towards one place, and a toast comes up out of it.
- **Entry file**: `glass-toast.tsx` (48248 B) — published
- **Import**: `import { GlassToaster, GlassToast, GlassToastTitle, GlassToastDescription, GlassToastAction, GlassToastClose, HAZE, ARRIVE, LEAVE } from '@/components/liquid-glass/glass-toast'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/toast.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-button.tsx`, `glass-gather.ts`, `glass-layer.tsx`, `glass-toast.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (2): `glass-toast-types`, `glass-toast-custom`
- **Docs**: https://liquidglass.onemorethink.dev/docs/toast

### Exported TypeScript (verbatim from `glass-toast.tsx`)

```ts
export { createToaster, toast } from '@ui-sdk/react/toast'

export type GlassToasterProps = {
  /** Renders each toast, with `GlassToast` and its parts. Left out, every toast is a `GlassToast` with its icon, title, description, cancel button and action. */
  children?: (toast: ToastData<ReactNode>, item: ToastItem<ReactNode>) => ReactNode
  /** The page leans in towards a toast as it arrives, and ripples as it lets go (default `true`). `false` leaves the page still. */
  gather?: boolean
  /** How far the stack keeps from the edges of the screen, in px (default 16). */
  offset?: number
  /** A name for the list, shown at the start of its header while the stack is open (Notifications, an app's name). Left out, the header is its two buttons alone. */
  title?: ReactNode
  /** The words on the header's buttons, in the page's language (default `{ less: 'Show less', clear: 'Clear' }`). */
  labels?: { less?: string; clear?: string }
  /** The toasts' glass: how much tint covers the page (0–1, default 0.6: white on a light page, black on a dark one). */
  tint?: number
  /** The toasts' glass: how much the page is frosted, in px like CSS `blur()` (default 10.25). */
  blur?: number
  /** Fine-tuning of the toasts' glass, merged over their own. */
  optics?: GlassOptics
  /** Classes for the region: `w-[min(22.5rem,calc(100vw-2rem))]` by default. */
  className?: string
} & Pick<ToastRegionProps, 'toaster' | 'side' | 'align' | 'maxVisible' | 'expanded' | 'shortcut' | 'pendingAnnouncement' | 'container' | 'aria-label'>

export type GlassToastProps = {
  /** The toast's content: its parts, and anything of yours. Left out: the title, the description and the action. */
  children?: ReactNode
  /** What stands before the text, in place of the type's icon (an avatar, an app's mark). `null`: nothing. */
  icon?: ReactNode
  /** Classes for the toast: `rounded-[22px]` by default. */
  className?: string
} & Omit<ComponentProps<typeof Toast>, 'children' | 'className' | 'render' | 'style'>

/**
 * The header's row has no glass to show: no tint, no line, no bend, no light and no shadow, and
 * no edge. It only frosts the page behind it, so the list's name reads over whatever the list
 * covers, and the frost has nowhere it begins: it reaches `x` px past the row on either side,
 * `top` px above it and `bottom` px below, and grows from nothing at that edge to `peak` of the
 * toasts' own blur `rampX` px in from the sides, `rampTop` px in from the top and `rampBottom`
 * px in from the bottom. It is `layers` layers of the page's own backdrop blur, each more
 * blurred than the one before it and begun a step further in, so the blur grows instead of a
 * blurred page fading in over a sharp one. Each blurs what the ones before it left, so in the
 * middle they add up to that blur (the square root of the sum of their squares). The least
 * blurred stays near 2 px: WebKit draws a blur of under two device px badly. The stack stands
 * 16 px from the edges of the screen, nearer than `x`: the frost is cut where the screen ends
 * (iOS would count what reaches past the edge into the width of the page), and its masks keep the
 * places they have uncut (`cut`). With no `rampBottom` it ends under the first toast. Read as the
 * header renders, so /toast-lab can tune it.
 */
export const HAZE = { x: 40, top: 50, bottom: 40, rampX: 143, rampTop: 120, rampBottom: 0, layers: 4, peak: 2 }

/**
 * A toast comes up once the page has leant in half way: `wait` is that share of the lean's time
 * (GATHER.in). It then grows from `from` of its size on a spring, a little past its size and
 * settled, while it fades up; the page lets go under it as it lands. The spring is the one
 * Dialog's pane rises on: mass 1, stiffness 256, damping 19.2 (omega 16, zeta 0.6). The page
 * softens around the place it leans in towards in a ring of blur `haze` px wide, wider for a
 * toast than for anything else that leans the page (GATHER.haze in glass-gather.ts, which Sweep
 * keeps). Read as each toast arrives, so /toast-lab can tune them.
 */
export const ARRIVE = { wait: 0.5, from: 0.8, mass: 1, stiffness: 256, damping: 19.2, haze: 40 }

/**
 * A toast goes where it stands, as a notification does when its cross is pressed: within `time`
 * seconds what it says blurs away (to `blur` px, a fifth of that on the very first frame), and
 * the glass fades as it grows to `scale` of its size, so the page shows sharp through it before
 * it has gone. The cross in its corner is gone on that first frame. Closed from its corner or
 * with a button, left by itself or cleared with the list, every toast goes this way; one that is
 * swiped away does too, on its way off to the side. Read as each toast arrives, so /toast-lab
 * can tune them.
 */
export const LEAVE = { time: 0.15, blur: 10, scale: 1.03 }

/**
 * The stack of toasts. Place it once, near the root of your app; `toast()` then shows a toast
 * from anywhere. It stands in the top layer, 16 px from the edges of the screen: at the end of the top
 * edge (the top right corner), or on the side and the end you give it.
 */
export function GlassToaster({ children, gather = true, offset = 16, title, labels, tint = TINT, blur = BLUR, optics, className = '', side = 'top', align = 'end', expanded = false, toaster, ...rest }: GlassToasterProps)

/** One toast: a pane of glass in the stack. Inside a `GlassToaster` only. */
export function GlassToast({ children, icon, className = '', ...rest }: GlassToastProps)

/** The toast's title (a `div`); its `title` when it has no children. Put it in a column with the description. */
export function GlassToastTitle({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof ToastTitle>, 'className' | 'render'>)

/** More detail under the title (a `div`); the toast's `description` when it has no children. */
export function GlassToastDescription({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof ToastDescription>, 'className' | 'render'>)

/**
 * The toast's action, like Undo: a soft pill in the toast's own tone, a link when the action has
 * an `href`. Its label is the action's own unless you give it children. A Promise from its
 * handler keeps the toast open and the button pending. A press lights the toast where it lands.
 */
export function GlassToastAction({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof ToastAction>, 'className' | 'render'>)

/** A button that closes the toast, as plain text beside the action (Dismiss, Got it). Its `action` runs first; a Promise from it keeps the toast open until it settles. */
export function GlassToastClose({ className = '', ...rest }: { className?: string } & Omit<ComponentProps<typeof ToastClose>, 'className' | 'render'>)

export default GlassToaster
```

### Upstream docs text

> News that arrives on the page: the page leans in towards the place where a toast is about to stand, the toast comes up out of it, and a ripple runs out as the page lets go. Toasts pile up behind the newest one; press the pile and it opens into a list under a header of glass buttons that shows less or clears it. Each toast is swiped away.

> Demo: `src/docs/demos/glass-toast-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- News that asks nothing of the visitor, or offers one way back: saved, sent, copied, archived with an Undo.
- The outcome of something that took a moment: an upload, a save over a slow connection. One toast loads, then turns into the result.
- Something nobody pressed: a message from someone else, a payment that came in.

**Not for**

- A question that must be answered: use Dialog with `alert`. A toast leaves by itself.
- What is wrong with one field of a form: say it beside the field, where it stays.
- Every row checked or every key typed: the page leaning in marks a moment, and a moment that repeats is noise. Keep such toasts rare, or give the toaster `gather={false}`.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/toast.json
```

> The behaviour (the queue and its timers, the top layer, the stack's measures, the swipe, F6 and Escape, the announcements to screen readers) comes from UI SDK, so Toast needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import { GlassToaster, toast } from '@/components/liquid-glass/glass-toast'

// Once, near the root of your app.
<GlassToaster />

// From anywhere: a component, a server action's callback, plain code.
toast('Event created')
toast.success('Changes saved', { description: 'Friday at 10:00' })
toast('Message archived', { action: { label: 'Undo', onAction: restore } })
```

Place `GlassToaster` once and call `toast()` from anywhere; it returns the toast's id. As a toast arrives, the page around where it will stand is drawn in towards that place for a third of a second, softening in a ring around it. Half way through, the toast comes up out of it: it fades up as it grows from 80%, lands a little past its size and settles, on the spring Dialog's pane rises on. Then the page lets go and one crest runs outwards, leaving it flat. The toast wears the glass of every surface that opens over the page (Dialog's pane, a Popover, a Menu): a 60% tint, a 10 px frost and a rim that bends the page it covers, and its text follows the tone of the glass.

The stack stands at the top right of the screen unless you place it elsewhere (`side`, `align`). Newer toasts come in front: the ones behind stand as tall as the newest, a little smaller each, and show 10 px under it. It looks the same wherever it stands, the newest on top and the rest under it: at the bottom of the screen the stack stands on its place, so the newest is lifted by the ones under it. Press the pile, or move the keyboard's focus into it, and it opens into a list, as a notification centre does: each toast under the one before it, below a header with the list's name (`title`) and two small glass buttons. The header's row only frosts the page behind it, with the toasts' own blur: no tint, no line, no bend and no edge. The frost has nowhere it begins: it grows from nothing well past the row to twice the toasts' blur under the name, so the name reads over whatever the list covers and no card stands behind it. Show less folds the list back into the pile. The other is a cross that opens into Clear while the pointer is on it, as Show less folds into an arrow, and dismisses every toast. The words are yours to translate (`labels`), `expanded` keeps the stack a list, and a list left with one toast closes by itself. The timers wait while the pointer or focus is in the stack. A toast leaves after five seconds (`duration`, in ms, on one toast or on a toaster made with `createToaster`; `Infinity` keeps it). It can be swiped towards the edge it stands on or the end it is aligned to, the glass following the finger over a picture of the page it already has, and the close button in its corner shows while the pointer is on it. However a toast is closed, it goes where it stands, as a notification does: within a seventh of a second what it says blurs away and the glass fades as it grows a little, so the page shows sharp through it before it has gone. A swiped one goes the same way on its way off to the side.

#### Types and promises

`toast.success`, `.info`, `.warning`, `.error` and `.loading` set the toast's type: it brings its own icon, and decides how the toast is announced (an error interrupts, the others wait for a pause). `toast.promise()` shows a loading toast and turns the same toast into the result when the promise settles; each message is a string, or options with a description and an action. A loading toast stays until it is updated or dismissed.

#### Every type, and a promise

> Demo: `src/docs/demos/glass-toast-types.tsx` (full source in `docs-full.md`)

#### Actions

An `action` is a soft pill at the end of the toast, like Undo; with an `href` it is a link. Pressing it runs `onAction` and closes the toast, and a Promise returned from it keeps the toast open and the button pending until it settles. A `cancel` is a second button, plain text beside the action, that only dismisses (`GlassToastClose` in a toast you render yourself). `onDismiss` tells you why a toast is closing (`timeout`, `swipe`, `close-press`, `escape-key`, `action`), and `dismissible: false` takes the swipe, Escape and the corner button away for a toast that has to be answered with its own button.

```tsx
const id = toast('Message archived', {
  action: { label: 'Undo', onAction: async () => { await restore() } },
  onDismiss: ({ reason }) => console.log(reason),
})

toast.update(id, { title: 'Message restored', type: 'success' })
toast.dismiss(id) // or toast.dismiss() for every toast
```

#### A toast of your own

The toaster's children render each toast. `GlassToast` is the pane of glass; put `GlassToastTitle`, `GlassToastDescription`, `GlassToastAction` and `GlassToastClose` in it, and anything of yours beside them. Empty, each part shows the text of the toast it is in. `icon` replaces the type's icon with an avatar or an app's mark, and whatever else a toast needs travels in `data`. `side` and `align` place the stack: `top` or `bottom`, and `start`, `center` or `end`; the page leans in wherever it stands.

#### Messages, at the bottom of the screen

> Demo: `src/docs/demos/glass-toast-custom.tsx` (full source in `docs-full.md`)

#### The page leaning in

The lean is `gatherPage()`, in `glass-gather.ts`, and it is ported from the page effect of glimm (glimm.dev, MIT): the gather that reads the page further out around a point, the ring of blur around it, and the crest and trough of the ripple are its, with its numbers, but for the ring, which is wider for a toast: 40 px of blur where glimm has 16 (Sweep's lean keeps 16). glimm moves the page itself, which takes HTML-in-Canvas (Chrome 157 and later). This moves a picture of the page, painted by the kit's own `dom-snapshot`, so it runs wherever WebGL2 does. The picture is of the field around the toast alone and is taken once (again every 120 ms only while something in it moves by itself), and it shows only where it moves the page: everywhere else, and before and after, the page under it is the page. A scroll or a resize lets go at once. It carries no colour band of its own.

```tsx
// The page stays still: toasts only come up.
<GlassToaster gather={false} />

// The lean by itself, for something of your own that arrives (a point of the viewport, CSS px).
import { gatherPage } from '@/components/liquid-glass/glass-gather'

gatherPage({ x: 640, y: 80 })

// The lean alone, for a page that waits on something it was asked for: you say how far in it is
// (0 to 1 is a toast's own lean; up to 2 is further in) and when it ends. `keep` is left as it
// is while the page leans in around it. The ripple is yours to run too: where its crest is, as a
// share of the field (0 to 1), and how strong.
import { leanPage } from '@/components/liquid-glass/glass-gather'

const page = leanPage({ x: 640, y: 400 }, { keep: button })
page?.lean(1)
page?.ripple(0.4, 1)
page?.end()
```

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `toast(message, options) / toast(options)` | `(…) => string` | — | Shows a toast and returns its id. `toast.success`, `.info`, `.warning`, `.error` and `.loading` set the type; `toast.promise(promise, { loading, success, error })` follows a promise; `toast.update(id, options)` changes one and `toast.dismiss(id?)` closes one, or all. |
| `title / description` | `ReactNode` | — | On a toast: the main message, and more detail under it. |
| `duration` | `number` | `5000` | On a toast, or in `createToaster({ duration })`: how long it shows, in ms. `Infinity` keeps it until it is dismissed. Timers wait while the pointer or focus is in the stack, and while the page is hidden. |
| `action` | `{ label, onAction?, href?, dismiss? }` | — | On a toast: a button that does something, like Undo. A Promise from `onAction` keeps the toast open until it settles; `href` makes it a link. |
| `cancel / dismissible / onDismiss` | `{ label, onCancel? } / boolean / (details) => void` | — | On a toast: a button that only dismisses it, whether the visitor can dismiss it (default `true`), and a callback with the reason it closes; `details.cancel()` keeps it. |
| `id / type / priority / data` | `string / ToastType / 'polite' \| 'assertive' / unknown` | — | On a toast: an id of your own (a toast with an id that is showing is updated in place), its type, how it is announced, and anything else for your own rendering. |
| `GlassToaster side / align` | `'top' \| 'bottom' / 'start' \| 'center' \| 'end'` | `'top' / 'end'` | Where the stack stands: the top right corner by default. On either side the newest is on top and the rest show under it. Swiping towards the side dismisses a toast and, unless it is centred, so does swiping towards the end it is aligned to. |
| `GlassToaster gather` | `boolean` | `true` | The page leans in towards a toast as it arrives, and ripples as it lets go. `false` leaves the page still. |
| `GlassToaster maxVisible / expanded` | `number / boolean` | `3 / false` | How many toasts show at once (the rest wait, with their timers stopped), and whether the stack is always a list (its header then has no Show less). |
| `GlassToaster title / labels` | `ReactNode / { less?: string; clear?: string }` | `— / { less: 'Show less', clear: 'Clear' }` | The name of the open list, at the start of its header (left out: the two buttons alone), and the words on those buttons, in the page's language. |
| `GlassToaster offset` | `number` | `16` | How far the stack keeps from the edges of the screen, in px. |
| `GlassToaster toaster` | `Toaster` | — | From `createToaster()`: a second queue, for a second toaster with its own toasts. |
| `GlassToaster shortcut / aria-label` | `string \| null / string` | `'F6' / 'Notifications'` | The key that moves focus into the stack and back (`null` turns it off), and the name of the region: set it in the page's language. |
| `GlassToaster tint / blur / optics` | `number / number / GlassOptics` | `0.6 / 10.25` | The toasts' glass, as on Card: how much tint covers the page, how much it is frosted (px), and the fine-tuning. |
| `GlassToaster children` | `(toast, item) => ReactNode` | — | Renders each toast, with `GlassToast` and its parts. Left out, a toast shows its icon, title, description, cancel button and action. |
| `GlassToast icon` | `ReactNode` | — | What stands before the text, in place of the type's icon. `null`: nothing. |
| `GlassToast className` | `string` | — | Classes for the pane: `rounded-[22px]` by default. |
| `GlassToastTitle / GlassToastDescription` | `children, className` | — | The toast's title and description; the toast's own text when they have no children. |
| `GlassToastAction onAction / dismiss` | `(event, details) => unknown / boolean` | — | The action's button. `onAction` runs in place of the toast's own; `dismiss={false}` keeps the toast open after it. |
| `GlassToastClose action` | `() => unknown` | — | A text button that closes the toast. Its `action` runs first; a Promise from it keeps the toast open until it settles. |

#### Accessibility

- Every toast is announced once through a live region, without taking focus: politely, and an error at once. Keep messages short, and give one that has to stay `duration: Infinity`.
- While it has toasts the stack is a landmark named Notifications: set `aria-label` in the page's language.
- F6 moves focus to the newest toast and back, and the pile opens into a list as the keyboard's focus comes in; Tab goes through the header's buttons, the toasts and their buttons, and Escape dismisses the toast that has focus. The stack stays reachable over a modal dialog.
- The timers wait while the pointer or focus is in the stack, while the page is hidden and while its window is inactive.
- With reduced motion the page stays still and a toast only fades. Without WebGL2 it is a plain frosted panel, and the page stays still too.

Source: https://liquidglass.onemorethink.dev/docs/toast

---

## 20. GlassDateReel — Spin

- **What**: Flick a wheel of dates: it glides on and lands on an entry.
- **Entry file**: `glass-date-reel.tsx` (35836 B) — published
- **Import**: `import { GlassDateReel, DATE_REEL } from '@/components/liquid-glass/glass-date-reel'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/date-reel.json`
- **Files installed (closure)**: `engine.ts`, `glass-date-reel.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (0): —
- **Docs**: https://liquidglass.onemorethink.dev/docs/date-reel

### Exported TypeScript (verbatim from `glass-date-reel.tsx`)

```ts
export type GlassDateReelMode = 'datetime' | 'date' | 'time'

export type GlassDateReelProps = {
  /** Which reels: date and time (default), the date alone, or the time alone. */
  mode?: GlassDateReelMode
  /** The value, as UI SDK's Date Input takes it: `"2026-12-10T09:00"`, `"2026-12-10"` or `"09:00"`. Pass it to control the picker. */
  value?: string | null
  /** The value it starts with when uncontrolled. Left out, the reels start at now. */
  defaultValue?: string | null
  /** Runs once a reel has come to rest on a new entry, and on every change from the keyboard. */
  onValueChange?: DateInputProps['onValueChange']
  /** The earliest value (ISO). Also where the year reel begins (default: 100 years back). */
  min?: string
  /** The latest value (ISO). Also where the year reel ends (default: 20 years ahead). */
  max?: string
  /** A 12 or 24 hour clock. Defaults to the locale's. */
  hourCycle?: 12 | 24
  /** The language for the reels' order, month names and AM/PM. Defaults to the page's. */
  locale?: string
  /** Dates that can't be chosen (UI SDK's matchers). Date modes only. */
  unavailable?: DateInputProps['unavailable']
  /** Minutes between two entries of the minute reel: 1 (default), 5, 10, 15 or 30. */
  minuteStep?: 1 | 5 | 10 | 15 | 30
  /** The reels turn in, one after another, the first time the picker is seen. Default `true`. */
  intro?: boolean
  disabled?: boolean
  readOnly?: boolean
  required?: boolean
  /** Submits the ISO value under this name. */
  name?: string
  form?: string
  /** UI SDK's controller (`createDateInputController()`, or `createTimeInputController()` with `mode="time"`), to set the value from elsewhere: the reels turn to it. */
  controller?: { setValue: (value: string | null) => boolean; getValue: () => string | null }
  'aria-label'?: string
  'aria-labelledby'?: string
  /** On the picker: its width (it is as wide as its reels by default). */
  className?: string
}

/**
 * The reels' geometry and motion, in rows (one row = `row` px). Measured on Arc UI's Date reel:
 * do not tune casually.
 *   angle   — a row turns the drum this far (radians: 20°)
 *   radius  — the drum's radius, in rows
 *   depth   — how far the eye is, in radii (the perspective that narrows a row as it turns away)
 *   fade    — a row's opacity is cos(angle)^fade
 *   drag    — px the finger moves for one row (about a row of the drum's arc at the band)
 *   friction — a flick glides on with velocity × e^(−friction·t), and lands on the entry it reaches
 *   spring  — a reel let go or stepped by a key settles on this spring
 *   set     — a value set from outside (the controller, a reset) turns the reels on this softer one
 *   stretch — past its first or last entry a reel follows the finger through rubberBand(d, limit, resistance)
 *   wheel   — px of a wheel's deltaY for one row, followed on a stiffer spring (`wheelSpring`)
 *   stagger — seconds between two reels setting off together (the way in, a value set from outside)
 *   intro   — rows each reel turns on its way in (one more for each reel after the first)
 *   reveal  — the reels' fade on their way in: its length, its curve, and how long after its start the reel turns
 */
export const DATE_REEL = {
  row: 36,
  angle: (20 * Math.PI) / 180,
  radius: 3.36,
  depth: 4,
  fade: 1.5,
  drag: 42,
  friction: 3,
  spring: { omega: 17.5, zeta: 1.04 },
  set: { omega: 12.75, zeta: 1.04 },
  stretch: { limit: 3, resistance: 0.5 },
  wheel: 60,
  wheelSpring: { omega: 52.5, zeta: 1.18 },
  stagger: 0.07,
  intro: 6,
  reveal: { duration: 0.36, ease: 'cubic-bezier(.22,1,.36,1)', turn: 0.12 },
}

export function GlassDateReel({
  mode = 'datetime',
  value,
  defaultValue,
  onValueChange,
  min,
  max,
  hourCycle,
  locale,
  unavailable,
  minuteStep = 1,
  intro = true,
  controller,
  className = '',
  ...rest
}: GlassDateReelProps)

export default GlassDateReel
```

### Upstream docs text

> A date and time picker of wheels that turn like a drum. Flick one and it glides on and lands on an entry; drag one past its end and it stretches and comes back. Every wheel is a segment of UI SDK's Date Input, so the keyboard, typing and the form work as in any date field.

> Demo: `src/docs/demos/glass-date-reel-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- A time that is near and roughly known: sending later, a reminder, a booking in the next weeks.
- A time alone (`mode="time"`), with a minute step that matches what can be booked (`minuteStep`).
- A touch screen, where turning a wheel is quicker than typing digits.

**Not for**

- A date people know by heart (a birthday) or one far off: typing it is quicker. Use UI SDK's Date Input.
- Choosing a day by where it falls in the week or month: a calendar shows that, a wheel does not.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/date-reel.json
```

> The behaviour (the segments in the locale's order, the arrow keys, typing digits, AM and PM, min and max, unavailable dates, the hidden input the form submits, the Field it is in) comes from UI SDK's Date Input (Time Input with `mode="time"`), so Date Reel needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import { GlassDateReel } from '@/components/liquid-glass/glass-date-reel'

<GlassDateReel aria-label="Send at" defaultValue="2026-12-10T09:00" minuteStep={5} onValueChange={(value) => schedule(value)} />
```

The value is UI SDK's: an ISO string, `"2026-12-10T09:00"` (`"2026-12-10"` with `mode="date"`, `"09:00"` with `mode="time"`), and `onValueChange` runs once a wheel has come to rest, not while it turns. The month, the day, the hour and the minute go round; the year ends. The clock is the page language's: 24 hours in Turkish, with no AM/PM wheel; in a 12 hour language (English) that wheel ends too. A tap on an entry above or below the band turns it in, and the mouse wheel turns a wheel too. To set the value from elsewhere (a button for tomorrow at nine), pass UI SDK's controller (`createDateInputController()`): the wheels turn to it one after another.

The motion was measured frame by frame on Arc UI's Date reel and rebuilt on the kit's own code (`DATE_REEL`): a row turns the drum 20° and narrows as it turns away, under the finger the drum's face moves with it, a flick slows by friction and is reshaped a little so that it lands on an entry exactly, and a wheel let go settles on a spring that does not bounce. The band across the wheels is a flat fill, not glass, and a sharp copy of the wheels above it shows what it holds.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | `'datetime' \| 'date' \| 'time'` | `'datetime'` | Which wheels: the date and the time, the date alone, or the time alone (on UI SDK's Time Input). |
| `value / defaultValue / onValueChange` | `string \| null` | — | As on UI SDK's Date Input, with the reason for each change. Left out, the wheels start at now. |
| `min / max` | `string` | — | The earliest and latest value (ISO); outside them the value is invalid and the text on the band turns red. They also bound the year wheel (100 years back and 20 ahead by default). |
| `minuteStep` | `1 \| 5 \| 10 \| 15 \| 30` | `1` | Minutes between two entries of the minute wheel. The arrow keys go from entry to entry, and a typed minute between two is taken to the nearer one. |
| `hourCycle` | `12 \| 24` | — | A 12 or 24 hour clock. Defaults to the locale's: 12 in American English, 24 in Turkish. |
| `locale` | `string` | — | The order of the wheels, the month names and the clock (AM/PM only where the language uses a 12 hour clock). Defaults to the page's language. |
| `unavailable` | `DateMatchers` | — | Dates that can't be chosen, as in UI SDK's Calendar. |
| `intro` | `boolean` | `true` | The wheels turn in one after another the first time the picker is seen. |
| `controller` | `DateInputController` | — | UI SDK's controller, to set, clear or focus it from elsewhere: the wheels turn to a value set this way. |
| `name / form / required / disabled / readOnly` | `UI SDK Date Input` | — | As on UI SDK's Date Input: the form submits the ISO value under `name`. |

#### Accessibility

- It is UI SDK's group of spinbuttons, named by its Field's label or `aria-label`: each wheel is the input of its segment, named by its unit and read with its value.
- Tab moves from wheel to wheel; the arrow keys, Page Up and Page Down, Home and End and digits change the focused one, and the wheel turns to what they set.
- On a phone a press turns the wheel and brings up no keyboard.
- With reduced motion the wheels go to their entry at once and only fade in.

Source: https://liquidglass.onemorethink.dev/docs/date-reel

---

## 21. GlassCarousel — Browse

- **What**: Drag a row of slides: the next one grows into the middle.
- **Entry file**: `glass-carousel.tsx` (89883 B) — held back upstream (no docs page/registry item published at this commit)
- **Import**: `import { GlassCarousel, GlassCarouselSlides, GlassCarouselItem, GlassCarouselControls, GlassCarouselIndicators, GlassCarouselPlay, GlassCarouselPrevious, GlassCarouselNext, CAROUSEL } from '@/components/liquid-glass/glass-carousel'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/carousel.json` (not in the published registry: copy by hand)
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-button.tsx`, `glass-carousel.tsx`, `glass-layer.tsx`
- **npm packages**: `@ui-sdk/core@0.1.0-beta.13`, `@ui-sdk/react@0.1.0-beta.13`
- **Demos** (1): `glass-carousel-basic`
- **Docs**: https://liquidglass.onemorethink.dev/docs/carousel (may 404: parked upstream)

### Exported TypeScript (verbatim from `glass-carousel.tsx`)

```ts
export { createCarouselController }

export type GlassCarouselProps = {
  children?: ReactNode
  className?: string
  /**
   * A slide's width, as a CSS length (default `min(72cqw, 308px)`; `cqw` is a share of the
   * carousel's width). In a vertical carousel it is a slide's height (default `min(60cqh, 308px)`;
   * `cqh` is a share of the carousel's height).
   */
  slideSize?: string
  /** How tall a vertical carousel is, as a CSS length (default `32rem`; `100%` fills what it is in). A horizontal one is as tall as its slides. */
  height?: string
} & Omit<ComponentProps<typeof Carousel>, 'children' | 'className' | 'render' | 'align' | 'slidesPerPage'>

export type GlassCarouselSlidesProps = {
  children?: ReactNode
  /** The window onto the slides (its corners: `rounded-[20px]` by default). */
  className?: string
  /** The row of slides inside it (the gap between two: `gap-4` by default). */
  contentClassName?: string
  /**
   * The slides go out of focus and fade away at the window's two ends (default false: a slide
   * is cut off where the window ends). `true` is the kit's ends; an object changes how wide an end is (`edge`, a CSS length: `cqw` is a share
   * of the carousel's own width) and how blurred a slide is at the very edge (`blur`, px; 0: the
   * ends only fade).
   */
  fade?: boolean | { edge?: string; blur?: number }
  /**
   * Thick glass on the window's two ends, which bends the slides that pass under it; the blur and
   * the fade lie over it (default false). `true` is the kit's glass (`CAROUSEL.bend`); an object
   * changes some of its numbers.
   */
  bend?: boolean | Partial<typeof CAROUSEL.bend>
} & Omit<ComponentProps<typeof CarouselViewport>, 'children' | 'className' | 'render'>

export type GlassCarouselItemProps = {
  /** What the slide shows, or a function of its state: its `index`, whether it is `active` (the current one) and `inView`. */
  children?: ReactNode | ((state: CarouselItemState) => ReactNode)
  className?: string
} & Omit<ComponentProps<typeof CarouselItem>, 'children' | 'className' | 'render'>

export type GlassCarouselControlsProps = {
  /** The controls, when you write them yourself. Left out: play (when the carousel has an `interval`), the dots, previous and next. */
  children?: ReactNode
  className?: string
} & Omit<ComponentProps<'div'>, 'children' | 'className'>

export type GlassCarouselIndicatorsProps = Disc & {
  /** How many slides there are, for the first paint on the server: the carousel knows only once it has measured them. */
  count?: number
  /** Names a slide's dot for screen readers (default `Slide 1`, `Slide 2`…). */
  label?: (slide: number) => string
} & Omit<ComponentProps<typeof CarouselIndicatorGroup>, 'children' | 'className' | 'render'>

export type GlassCarouselStepProps = Disc & { children?: ReactNode } & Omit<ComponentProps<typeof CarouselPrevious>, 'children' | 'className' | 'render'>

export type GlassCarouselPlayProps = Disc & {
  /** What the button is called while the carousel stands still and while it turns (default `Start slide rotation`, `Pause slide rotation`). */
  labels?: { play: string; pause: string }
} & Omit<ComponentProps<typeof CarouselPlayToggle>, 'children' | 'className' | 'render'>

export function GlassCarousel({ children, className = '', orientation = 'horizontal', slideSize, height = '32rem', controller, style, ...rest }: GlassCarouselProps)

export function GlassCarouselSlides({ children, className = '', contentClassName = '', fade = false, bend = false, ...rest }: GlassCarouselSlidesProps)

/** One slide. What it shows is its children, held in the one face that shrinks and dims. */
export function GlassCarouselItem({ children, className = '', ...rest }: GlassCarouselItemProps)

export function GlassCarouselControls({ children, className = '', ...rest }: GlassCarouselControlsProps)

/**
 * The pill of dots, one for each slide: a tablist with one tab stop, arrows between the dots, Home
 * and End for the ends. The pill is the glass of the buttons beside it, as a surface: it does not
 * swell, and a dot pressed in it lights the glass around it. The dots take the glass's own tone.
 */
export function GlassCarouselIndicators({ className = '', material = 'clear', tint, count, label = (slide) => `Slide ${slide}`, ...rest }: GlassCarouselIndicatorsProps)

/** Starts and stops the carousel turning by itself. Its icon changes as every glass button's does (GlassSwap). */
export function GlassCarouselPlay({ className = '', material, tint, labels = { play: 'Start slide rotation', pause: 'Pause slide rotation' }, ...rest }: GlassCarouselPlayProps)

/** Shows the slide before (the one above, in a vertical carousel, where its arrow points up). At the first one it stays focusable and does nothing, unless the carousel loops. `children` replaces the icon. */
export function GlassCarouselPrevious({ children, className = '', material, tint, ...rest }: GlassCarouselStepProps)

/** Shows the slide after (the one below, in a vertical carousel, where its arrow points down). At the last one it stays focusable and does nothing, unless the carousel loops. `children` replaces the icon. */
export function GlassCarouselNext({ children, className = '', material, tint, ...rest }: GlassCarouselStepProps)

export default GlassCarousel
```

Long constants (read in the file; the engine ones are reproduced in `engine-and-tokens.md`): `CAROUSEL` (const, line 112, 58 lines).

### Upstream docs text

> A row of slides you browse by dragging, flicking or stepping through. The current slide sits in the middle and its neighbours wait at the sides, smaller and dimmer; under them a pill of dots whose current one is a bar, and round buttons of glass.

> Demo: `src/docs/demos/glass-carousel-vertical.tsx` (full source in `docs-full.md`)

**Use it for**

- A short set of peers (products, case studies, photos) where the neighbours in view hint that there is more.
- A gallery browsed by drag, flick, trackpad swipe or the arrow keys.
- Highlights that rotate by themselves, with a pause button in sight (`interval`).

**Not for**

- Things people must see: what is on the fourth slide is seen by few. Show them all, in a grid or a list.
- Steps that follow each other (a form, an onboarding): a carousel has no order to finish.
- A long set: every slide stays mounted. Keep it to a handful.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/carousel.json
```

> The behaviour (native scrolling and snapping, the drag and its pull past an end, the arrow keys, Home and End, the loop, rotation and what pauses it, the roles and the announcements) comes from UI SDK's Carousel, so Carousel needs `@ui-sdk/core` and `@ui-sdk/react`. The install command adds them at the exact version this was built on: UI SDK is in beta and its API may still change.

#### Usage

```tsx
import { GlassCarousel, GlassCarouselControls, GlassCarouselItem, GlassCarouselSlides } from '@/components/liquid-glass/glass-carousel'

<GlassCarousel aria-label="Harbour suites" interval={3000}>
  <GlassCarouselSlides>
    <GlassCarouselItem><img src="/suite-1.jpg" alt="Sea view suite" className="rounded-[20px]" /></GlassCarouselItem>
    <GlassCarouselItem><img src="/suite-2.jpg" alt="Garden suite" className="rounded-[20px]" /></GlassCarouselItem>
    <GlassCarouselItem><img src="/suite-3.jpg" alt="Loft suite" className="rounded-[20px]" /></GlassCarouselItem>
  </GlassCarouselSlides>
  <GlassCarouselControls />
</GlassCarousel>
```

A slide is as wide as `slideSize` says, `min(72cqw, 308px)` unless you say: `cqw` is a share of the carousel's own width, so it sizes to where you put it and not to the screen. What a slide shows is yours: a picture, a card. The slide in the middle is the only one you can reach into; a tap on a neighbour brings it to the middle. The page is counted from 1 (`page`, `defaultPage`, `onPageChange`), as in UI SDK.

`GlassCarouselControls` with nothing in it is the row under the slides, as wide as the slide in the middle: the dots, then previous and next at its end, and a play button at its start when the carousel has an `interval`. Where they need more room than the slide is wide (many dots under a narrow slide), the row is as wide as they are, the same way out on both sides. The buttons are the kit's own Button, `lg`, as 48 px discs, on a phone too (32 px only under a carousel too narrow for the row to fit in at 48): clear glass unless you colour them (`material="tinted"` and a `bg-*` class). To leave some out or to order them yourself, write its children: `GlassCarouselPlay`, `GlassCarouselIndicators`, `GlassCarouselPrevious`, `GlassCarouselNext`. The first time the controls are seen they come up from below, and where a play button stands right before the dots the two come as one body of glass: the pill's end then draws back, and the button swells where it belongs and pinches off, as a layer buds off Search's field. Previous and next, in the row the kit fills, arrive the same way: one body that the first of them buds off. With reduced motion they only fade in. Like every Button, each of them can be held and dragged: it follows the pointer a little way and swings back.

The look and its numbers are those of Arc UI's Carousel (MIT), read from its source (`CAROUSEL`): a slide one step from the middle is at 0.9 of its size and half as bright, written from where the slides are on the screen, every frame they move, so nothing lags the finger. The dots are those of Chánh Đại's Apple Carousel (MIT), brought to this row's 48 px: a pill of the same glass as the buttons holds them, the current one is a bar three dots wide whose width changes over 400 ms, and while the carousel turns by itself a fill runs along the bar from its start over the slide's time, and waits while the pointer is over the carousel. A carousel that stands still shows the bar full.

At the window's two ends a slide is cut off, unless you ask for more: with `fade` on `GlassCarouselSlides` the slides go out of focus and fade away there. That is a progressive blur after Skiper UI's, in four layers of `backdrop-filter`, each in its own band and twice as blurred as the one inside it (16 px at the very edge), under a mask that fades the window itself, so it works over any page colour. The blur is there from Tailwind's `sm` up: on a phone a backdrop blur over a row that moves stutters, and the ends only fade. An object in place of `true` changes them: `edge` is how wide an end is (a CSS length; `min(20cqw, 240px)` by default, a fifth of the carousel's width and never over 240 px) and `blur` how blurred a slide is at the very edge (px; `0` leaves only the fade).

With `bend` on `GlassCarouselSlides` the ends are thick glass as well, as in the example above: what is under an edge is pushed towards the middle, more along the slides' middle line than at their top and bottom, and its colours part, like through the rim of a lens. The law of that bend (a push and a swell that fall off exponentially from each edge) is that of HorizonX's Glass Edge Slider, read off its running preview; the numbers are the kit's own (`CAROUSEL.bend`). The slides stay DOM: each is pictured once, a small WebGL2 canvas over each end draws the pictures bent in the frame the slides move, and the bend is exactly nothing at the glass's inner end, where it meets the page. The blur and the fade lie over the glass, so the bent slides go out of focus and fade as the plain ones do, and take part of the bend and of the colours with them: a narrower, less blurred end (`fade={{ edge: '3rem', blur: 6 }}`) lets more of the glass show, and `fade={false}` leaves the glass alone. Without WebGL2, and while the browser has taken the glass's context away (it is made and drawn again once the browser hands it back), the ends only blur and fade. A slide is pictured again when it is resized, when its text changes, when the theme does or when a picture inside it arrives; what changes inside it otherwise (a hover state, a video) does not show under the glass.

`orientation="vertical"` stands the carousel up: a column of slides that scrolls up and down, the neighbours above and below, and the ends (`fade`, `bend`) at the top and the bottom. A column has no height of its own, so the carousel is as tall as `height` says (`32rem` unless you say; `100%` fills what you put it in), `slideSize` is a slide's height (`min(60cqh, 308px)`: `cqh` is a share of the carousel's height) and a slide is as wide as the column, so the carousel's own width is what you set (`max-w-*`). `GlassCarouselControls` becomes two columns at the middle of the carousel's height, what is in one as near the next as in the row under a horizontal carousel: play over the dots (one under the other, with a bar that fills downwards) at the slides' start, and up over down at their end (the buttons are 32 px in a carousel under 420 px tall or under 340 px wide, where two columns of 48 px would leave the slides too little room). They arrive as the row does: one body of glass from below, the play button then budding off the pill's top and the up button off the down one's. The glass above casts its shadow on the one below. Write its children and it is one such column, on the side you write it on: before `GlassCarouselSlides` at their start, after them at their end. Up and Down move a slide. On a touch screen a vertical carousel takes the swipe that would scroll the page, so leave room beside it to scroll the page by.

#### Examples

#### Horizontal

> Demo: `src/docs/demos/glass-carousel-basic.tsx` (full source in `docs-full.md`)

Without `orientation` the carousel is a row: the slides scroll sideways, the neighbours wait at the two sides, and `GlassCarouselControls` is the row under them. Left and Right move a slide.

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `aria-label` | `string` | — | Names the carousel for screen readers. Required unless something labels it. |
| `orientation` | `'horizontal' \| 'vertical'` | `'horizontal'` | A row of slides, or a column that scrolls up and down with its controls on its two sides. |
| `slideSize` | `string` | `'min(72cqw, 308px)'` | A slide's width, as a CSS length. `cqw` is a share of the carousel's width. In a vertical carousel it is a slide's height, `min(60cqh, 308px)` by default: `cqh` is a share of the carousel's height. |
| `height` | `string` | `'32rem'` | How tall a vertical carousel is, as a CSS length. `100%` fills what it is in. A horizontal one is as tall as its slides. |
| `page / defaultPage / onPageChange` | `number` | `1` | The current slide, from 1, as on UI SDK's Carousel, with the reason for each change. `onPageChangeComplete` runs once the slides have come to rest. |
| `interval` | `number` | — | Milliseconds a slide is shown while the carousel turns by itself. Adds the play button to the controls. |
| `playing / defaultPlaying / onPlayingChange` | `boolean` | `false` | Whether it turns by itself. It does not start by itself under reduced motion; the pointer over it, keyboard focus in it, a hidden tab and being out of view hold it. |
| `loop` | `boolean` | `false` | The slides go round: next on the last one comes to the first. |
| `skipSnaps / dragFree / drag` | `boolean` | — | As on UI SDK's Carousel: a fast swipe may pass slides, a drag may coast to where it stops, and whether swipes move the slides at all. |
| `controller` | `CarouselController` | — | UI SDK's controller (`createCarouselController`, exported here too), to page or play it from elsewhere. |
| `GlassCarouselSlides bend` | `boolean \| Partial<typeof CAROUSEL.bend>` | `false` | Thick glass on the window's two ends, under the blur and the fade where `fade` is on: a slide that passes under it is pushed towards the middle and its colours part. An object changes some of the glass's numbers: `push`, `reach`, `swell`, `swellReach`, `bow`, `depth`, and `split`, which parts the colours. |
| `GlassCarouselSlides fade` | `boolean \| { edge?: string; blur?: number }` | `false` | The slides go out of focus and fade away at the window's two ends; without it they are cut off there. An object changes how wide an end is (`edge`, a CSS length) and how blurred a slide is at the very edge (`blur`, px; `0`: the ends only fade). |
| `GlassCarouselSlides className / contentClassName` | `string` | — | Classes for the window onto the slides (`rounded-[20px]` by default) and for the row in it (`gap-4`). |
| `GlassCarouselItem children` | `ReactNode \| (state) => ReactNode` | — | What the slide shows, or a function of its state: `index`, `active`, `inView`. |
| `GlassCarouselControls children` | `ReactNode` | — | The controls, when you write them yourself. Left out: play (with an `interval`), the dots, previous and next. |
| `GlassCarouselIndicators count / label` | `number / (slide) => string` | — | `count`: how many slides, for the server's first paint. `label`: names a slide's dot (default "Slide 1"). |
| `GlassCarouselPrevious / Next / Play / Indicators material, tint` | `'clear' \| 'tinted', number` | `'clear'` | The glass of a button, or of the pill of dots, as on Button. `aria-label` names previous and next; `labels` names play and pause. |

#### Accessibility

- It is UI SDK's carousel: a region with `aria-roledescription="carousel"`, slides labelled "1 of 5", and the dots a tablist with one tab stop. A change of slide is announced politely, and not while it turns by itself.
- Left and Right move a slide (Up and Down in a vertical carousel), Home and End go to the ends; on the dots the arrows move between them.
- Slides out of the middle are `inert`: their links take no focus. Previous and next stay focusable at the ends (`aria-disabled`), so focus is not dropped.
- Rotation never starts unasked under reduced motion, stops when keyboard focus enters or the user pages, and always has a pause button in sight.
- With reduced motion the slides jump to their place and the bar does not fill.

Source: https://liquidglass.onemorethink.dev/docs/carousel

---

## 22. sweepPage — Turn

- **What**: A wave of colour crosses the screen, and the next page is there behind it.
- **Entry file**: `glass-sweep.ts` (88052 B) — published
- **Import**: `import { sweepPage, SWEEP, SWEEP_CSS } from '@/components/liquid-glass/glass-sweep'`
- **Install**: `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/sweep.json`
- **Files installed (closure)**: `dom-snapshot.ts`, `engine.ts`, `glass-gather.ts`, `glass-sweep.ts`, `glass-wave-model.ts`, `glass-wave-renderer.ts`
- **npm packages**: none
- **Demos** (1): `glass-sweep-options`
- **Docs**: https://liquidglass.onemorethink.dev/docs/sweep

### Exported TypeScript (verbatim from `glass-sweep.ts`)

```ts
/**
 * The turn. Times in ms: `gather` is how long the page takes to lean in while the work runs (and
 * the least the work is given), `snap` how long the rest of the way takes once it is done (the
 * whole way: less from where the lean already is), `release` how long the page takes to let go
 * (the old page, that is: what is left of the lean goes with it once the band has crossed),
 * `run` how long the band travels, `ramp` how long it takes to come up to strength. `hold` is how
 * far in the page leans while it waits and `strike` how far in the blow takes it once the work is
 * done (1 is as far as a slide pulls the page at most; up to 2 is further in), `sink` how far what
 * was pressed goes in with the page once its sweep has begun (0: it is left as it is, the page
 * leaning in around it; 1: it shrinks towards the point as the page beside it does; a slide's pull
 * before the sweep is never touched), `beat` how long the blow waits once the work is done (ms; 0:
 * it lands at once): what was pressed shows its success in that time, its swell and its light, and
 * the blow lands as the light fades (the page takes that much longer to lean in, so it never stands
 * still), and `peek` how far
 * along its travel the band waits. The blow lands as the band leaves: a crest runs out of the
 * slide through the old page, `ripple` strong (0: none; 1: a toast's own) and `rippleRun` ms to
 * the end of the lean's field. The band: `tight` is how narrow it is (higher is narrower), `curve` how far its ends
 * trail its middle (a share of the screen's height), `alpha` its strength at the crest,
 * `brightness` its colour on a light page and `dim` on a dark one, `swell` the highlights on the
 * crest. `palette` is a + b × cos(2π(c × t + d)), a triplet each. `from` is where the band comes
 * from: a side of the screen, or `center`, a ring that opens from the place that was pressed.
 * `colors` is four colours of your own (hex) in place of the palette; `null` keeps the palette. A
 * band given colours is a front with a wake (`wake`), and reads them from the back of the wake to
 * its front: deep, vivid, light, pale. `edge` is how far in from the edges of the screen the band leaves its colour
 * where it has passed (CSS px; 0: it leaves none). `tones` is how far the colours run across the
 * band's own width and along it (round a ring), so that it shows several of them at once
 * (0: the band is the colour of where it is on the screen, as glimm's is). `soft` is how wide the
 * old page runs into the new one under a band from a side, in half-widths of the band either side
 * of its crest (0: the old page is cut along the crest; glimm's own dissolve is 1.2), and `dusk`
 * how much the rest of the page darkens while it leans in, least at the point (0 to 1; glimm's is
 * 0.09). `wake` turns a band with `colors`
 * into a front with a wake, and is how long the wake is (CSS px; 0: that band is a crest too, as
 * above, its four colours run into one another); the palette's band is a crest whatever it is.
 * `line` is how thick the pale line at the front is (CSS px) and `dots` how many specks of
 * light the wake carries (0 to 1). With a wake, `tones` is how uneven its length is, and `linger`
 * how long the colour stays on an edge: until the front is that many screens past it.
 * While the slide is pulled (`pullPage`): `drag` is how far in the page has leaned by the end of
 * the track (0 to 1; 0: it waits for the slide to end), `dragCurve` how the lean follows the thumb
 * (1: with it, higher: late, lower: early) and `dragHaze` how soft the ring around the point is
 * by then (0 to 1). `warm` is how long after `pullPage` is called what the lean and the sweep make
 * the first time is made ahead (ms; 0: as they are first needed, in the middle of the first pull).
 * `look` is what crosses the screen once the page has been struck: `wave`. (`band` is the band
 * that plays where there is no WebGL2, which all of the numbers above about a band belong to; it
 * is not offered as a look, and is kept only for a turn that is drawn as glimm's own, such as a
 * theme switch.) `wave` is the wave's own numbers, over the defaults of
 * its type (a ring for `center`, a front for a side; see glass-wave-model.ts), and `letGo` how long
 * the page takes to let go of its lean as the wave leaves (ms).
 */
export type SweepFrom = 'top' | 'bottom' | 'left' | 'right' | 'center'

/** What crosses the screen once the page has been struck: the wave. `band` is the band that plays where there is no WebGL2, not a look to choose. */
export type SweepLook = 'wave' | 'band'

/** Any of the wave's own numbers (`glass-wave-model.ts`), over the defaults of its type. Lengths are in points: they grow with the screen. */
export type SweepWave = Partial<Omit<WaveStyle, 'type' | 'palette' | 'cornerRadius'>>

export const SWEEP = {
  look: 'wave' as SweepLook,
  wave: {} as SweepWave,
  letGo: 240,
  from: 'top' as SweepFrom,
  colors: null as readonly string[] | null,
  edge: 0,
  tones: 1,
  soft: 0,
  dusk: 0,
  wake: 600,
  line: 30,
  dots: 0.5,
  linger: 0.5,
  drag: 0.2,
  dragCurve: 3,
  dragHaze: 1,
  warm: 3000,
  gather: 1500,
  hold: 1.35,
  strike: 1.8,
  sink: 0,
  beat: 0,
  snap: 700,
  ripple: 1,
  rippleRun: 900,
  release: 1200,
  run: 1700,
  ramp: 140,
  peek: 0.08,
  tight: 15,
  curve: 0.4,
  alpha: 1.1,
  brightness: 1.8,
  dim: 1.8,
  swell: 0.3,
  palette: {
    a: [0.3868, 0.4775, 0.9051],
    b: [0.3987, 0.2431, 0.0931],
    c: [0.5, 0.5, 0.5],
    d: [0.4333, 0.0268, 0.7671],
  },
}

/**
 * The view transition's pictures, placed by hand: the browser's cross-fade is off, the old page
 * stays in front of the new one (the sweep cuts it to what is ahead of the band), and the lean
 * and the band are layers of their own that keep being drawn. What a ring comes out from under
 * (`data-sweep-kept`, for as long as the turn lasts) is a layer over the band: as it is on the
 * new page when it is still there, and as a picture of what it was when it is not. The pictures
 * stay up until the sweep ends the transition, and take no press. All of it holds only while a sweep is on the
 * screen (`html[data-sweep]`). Added to the page once, on the first sweep. The page's own
 * view transition names are held off by `unname` (`data-sweep-unnamed`), not by a rule on every element.
 */
export const SWEEP_CSS = `

export type SweepOptions = {
  /** What the page leans in towards: a point of the viewport, CSS px. */
  at: { x: number; y: number }
  /** The element that was pressed: it is left as it is while the page leans in around it. */
  keep?: Element
  /**
   * What a ring (`from: 'center'`) comes out from under: the band is drawn around it, not over
   * it, and it stays in front until the ring has left it behind. Default: `keep`. `null`: nothing
   * is kept clear of the ring, and it crosses what was pressed as it crosses the page. That is for
   * glass the page shows through: kept clear, it would be a hole of the page's colour in the band.
   */
  under?: Element | null
  /** How far the lean reaches, as `leanPage` takes it (CSS px; default: the shorter side of the screen). */
  span?: number
  /** A line of the viewport the lean does not reach above (CSS px from its top), as `leanPage` takes it: what runs by itself up there is left alone. */
  above?: number
  /** Where the band comes from: a side of the screen, or `center`, a ring that opens from `at`. Default: `SWEEP.from`. */
  from?: SweepFrom
  /**
   * Four colours of your own (hex), from the back of the band's wake to its front (deep, vivid,
   * light, pale); `null` is the kit's palette. Default: `SWEEP.colors`.
   */
  colors?: readonly string[] | null
    /**
   * Numbers of `SWEEP` for this turn alone: a turn that is not the app's usual one (a quick one,
   * a palette of its own) without touching `SWEEP`. `from` and `colors` above win over it.
   */
  tune?: Partial<typeof SWEEP>
  /**
   * What the page waits on, as it is: the wave gathers and leaves when it settles. (Where the
   * page leans in first, after a slide's pull or under the band, it leans for as long as this
   * takes, `SWEEP.gather` ms at the least, so that the lean is seen however soon the work is done.)
   */
  work: Promise<unknown>
  /** Turns the page. It runs inside the view transition, so what it returns is waited for (200 ms at most). */
  change: () => unknown
}

/**
 * Turns the page behind a band. `false` when nothing plays (reduced motion, no WebGL, no view
 * transitions, a hidden page, or a sweep already on the screen): `change` is not called then.
 */
export function sweepPage({ at: point, keep, under = keep, span, above, tune, work, change, ...own }: SweepOptions): boolean

/**
 * What a sweep from a control is given: the point the page leans in towards, what is left as it
 * is, and how far the lean reaches. The page leans in towards where the band comes from, so that
 * the bend and the light are one thing: for a band from a side, the place on that side of the
 * screen in line with the control (the band's middle, the first of it to come, is in line with it
 * too); for a ring, the control's middle, or the far end of a slide's track, where the slide
 * ended. A ring comes out from under the control itself, or from under a slide's thumb: its track
 * has drawn in around the thumb by then, and a band kept clear of where the track was would show
 * its shape. What is left as it is, is the control, or the box around it marked
 * `data-sweep-keep`: glass reaches past its host (a held thumb's shadow falls under the track),
 * and the picture of the page, which lies over everything, would cut it off at the host's edge.
 * The lean stays under anything above the control that is marked `data-sweep-above` (a band from
 * the top is leaned towards from under it, and a ring's reach stops short of it): what runs by
 * itself up there (a marquee) would stand still in a picture, and have it taken again and again.
 * `from` is where the band will come from, when it is not `SWEEP.from`.
 */
export function sweepFrom(control: Element, from: SweepFrom = SWEEP.from): Pick<SweepOptions, 'at' | 'keep' | 'under' | 'span' | 'above' | 'from'>

/**
 * What a sweep makes the first time it plays, made ahead of it while the page is idle: the lean's
 * context, program and first picture of the page, and the wave's four programs (the band's one,
 * where the band is the look). Made as they are first needed they are made in the middle of the
 * gesture, a shader at a time, on frames in which the thumb is moving: the first pull of a slide
 * then stops twice, once as the thumb leaves and once as it arrives. `control` is what will be
 * pressed (the lean is warmed around it as `sweepFrom` gives it), `from` as `pullPage` takes it.
 * One step per idle period, so a press is never kept waiting for more than one. Returns what
 * stops it. `pullPage` calls it, `SWEEP.warm` ms after it is called itself (0: never).
 */
export function warmSweep(control?: Element, from: SweepFrom = SWEEP.from): () => void

/**
 * The page leans in as a slide is pulled, before its sweep: `SWEEP.drag` of the way by the end of
 * the track, back with the thumb when it is let go early. The `sweepPage` that the slide's
 * `onConfirm` calls takes the lean from where the slide left it. `slider` is the slide itself
 * (`role="slider"`): how far along it is, is read from its `aria-valuenow`. `from` is where the
 * band will come from, when it is not `SWEEP.from`. Returns what stops it. Nothing leans where no
 * sweep would play. What the lean and the sweep make the first time is made ahead, once the page
 * has been there for `SWEEP.warm` ms (see `warmSweep`): a press before that makes it as it goes.
 */
export function pullPage(slider: Element, from: SweepFrom = SWEEP.from): () => void
```

### Upstream docs text

> A page that turns behind a wave of colour: when the work is done the page is drawn a little towards where the wave will leave from, the wave crosses the screen, bending and blurring the page as it passes and leaving its colour on the edges, and the next page is there behind it. You choose where it comes from and what it is coloured with.

> Demo: `src/docs/demos/glass-sweep-basic.tsx` (full source in `docs-full.md`)

**Use it for**

- The one step that changes everything on the screen: signing in, paying, opening the product from its landing page.
- A page that has to wait for something first (a route that loads, a request): the lean is the wait, and the wave leaves when it is over.
- The end of a Slide to Confirm: the page starts leaning in while the thumb is still being pulled (`pullPage`).

**Not for**

- Every link and every tab: it takes the whole screen for two seconds. Ordinary navigation just navigates.
- Something that changes a part of the page: a Dialog, a Popover or an Accordion opens where it is.
- News nobody asked for: that is Toast. Its page leans in the same way, and stays the same page.

```bash
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/sweep.json
```

> Sweep needs no package and is not a React component: it is a function you call. The turn is a view transition (the View Transitions API), and the wave and the lean are drawn with WebGL. Where one of them is missing, or with reduced motion on, `sweepPage` plays nothing and returns `false`: turn the page yourself, as the examples do. It brings its own CSS, added to the page on the first sweep.

#### Usage

```tsx
import { GlassButton } from '@/components/liquid-glass'
import { sweepFrom, sweepPage } from '@/components/liquid-glass/glass-sweep'

function open(button: Element) {
  const work = router.preloadRoute({ to: '/app' })      // what the page waits on
  const change = () => router.navigate({ to: '/app' })  // what turns it
  // false: nothing plays here (reduced motion, no WebGL, no view transitions).
  if (!sweepPage({ ...sweepFrom(button), work, change })) work.then(change)
}

<GlassButton onClick={(event) => open(event.currentTarget)}>Open the app</GlassButton>
```

`sweepFrom(control)` gives the sweep what it needs from the control that was pressed: the point the wave will come from (the place on that side of the screen in line with the control, or the control itself for a ring), and the control itself, which is left as it is, live. `work` is a promise the page waits on, as it is: nothing moves until it settles. Then `change` runs, inside a view transition: whatever it does (a navigation, a state update flushed with `flushSync`), the new page has to be there when it returns or resolves. The wave gathers for a moment, drawing the page a little towards where it leaves from, and crosses, with the old page still ahead of it and the new one behind. The new page takes presses as soon as the wave's front has left the screen, and a press, a scroll or a key ends the turn at once. One sweep plays at a time, and what was pressed takes no second press until the turn is over (it is `inert` for that long). A `work` that fails lets the page go without turning it.

#### Where it comes from, and its colours

`from` is where the wave comes from: `top` (the default), `bottom`, `left` or `right` send a front across the screen from that side; `center` opens a ring from under the control instead: the wave goes around the control, never over it, and the control stays in front until the ring has left it behind. Before it leaves, the wave draws the page a little towards that same place. `colors` is four colours of your own, as hex; `null` is the kit's own palette (cyan, blue, indigo, purple). The wave runs through the four, read from its back to its front: deep, vivid, light, pale. The pale one rides ahead of the front, and the deep one trails it. Give them to one call, or set them once for the whole app on `SWEEP`, the object every sweep reads its defaults from. Choose below and play it: a set fills the four colours, and each of the four can be changed. What you see is what the call under the button gives you.

#### Choose a side and four colours, then play it

> Demo: `src/docs/demos/glass-sweep-options.tsx` (full source in `docs-full.md`)

```tsx
import { SWEEP, sweepFrom, sweepPage } from '@/components/liquid-glass/glass-sweep'

// From the back of the wake to its front: deep, vivid, light, pale.
const GREEN = ['#0d4d1e', '#3fae2a', '#86d44a', '#e4f5dc']

// For one call:
sweepPage({ ...sweepFrom(button, 'left'), colors: GREEN, work, change })

// Or once, for every sweep in the app:
SWEEP.from = 'left'
SWEEP.colors = GREEN
```

#### After a slide

A Slide to Confirm is pulled before it is confirmed, and the page can lean in with the pull: `pullPage(slider)` draws the page in a little as the thumb goes, and takes it back with the thumb when it is let go early. The `sweepPage` that the slide's `onConfirm` calls carries on from where the slide left the page. Give it the slide itself, the element with `role="slider"`. A box around the slide marked `data-sweep-keep` is what the page leans in around, instead of the track alone: a held thumb's shadow falls outside the track, and the picture of the page would cut it off there. The picture fades out over the box's padding, from its edge inwards (over the narrowest of the four), so what the glass casts into that room, the light of a thumb that ended in success too, fades with it and is never cut on a line. Something above the control that moves by itself (a marquee) is marked `data-sweep-above`, and the lean stops short of it.

```tsx
import { useEffect, useRef } from 'react'

import { GlassSlideToConfirm } from '@/components/liquid-glass'
import { pullPage, sweepFrom, sweepPage } from '@/components/liquid-glass/glass-sweep'

const slide = useRef<HTMLDivElement>(null)
const slider = () => slide.current?.querySelector('[role="slider"]')

// The page leans in as the thumb is pulled. What it returns stops it.
useEffect(() => {
  const control = slider()
  if (control) return pullPage(control)
}, [])

const open = () => {
  const work = router.preloadRoute({ to: '/app' })
  const change = () => router.navigate({ to: '/app' })
  const control = slider()
  if (!control || !sweepPage({ ...sweepFrom(control), work, change })) work.then(change)
  return work  // the slide shows its spinner until then
}

// Room for the thumb's shadow: the page leans in around this box.
<div ref={slide} data-sweep-keep="" className="rounded-[80px] px-8 pt-3 pb-16">
  <GlassSlideToConfirm onConfirm={open}>Slide to open</GlassSlideToConfirm>
</div>
```

#### The numbers

What crosses the screen is a wave (`SWEEP.look`, `'wave'`): it bends and blurs the page along its front, throws particles ahead and leaves its colour on the edges of the screen, and the new page is the page itself right behind it. It is Jakub Antalik's Distortion Waves (libraries.dev/waves, MIT), its two files taken whole into the kit (`glass-wave-model.ts`, `glass-wave-renderer.ts`); its own numbers go in `SWEEP.wave`, over the defaults of its type, and `SWEEP.letGo` is how long the page takes to let go as it leaves. On a light page it takes the package's look for a light surface (fainter colour, a lighter blur, a near-black line and particles), decided by the page's own colour as the wave leaves. A wave from an edge of the screen gathers on that edge first (the page drawn towards it, light and particles running in) and the page is not leaned in before it; a ring from under a control keeps the lean and the blow and leaves at once. Where there is no WebGL2 the band that came before it plays in its place. Everything else about the turn is a number on `SWEEP`, read as each sweep begins: how long the page leans in (`gather`), how far in it waits and how far the blow takes it (`hold`, `strike`), the ripple that leaves the control (`ripple`, `rippleRun`), how long the page takes to let go and the band to cross (`release`, `run`), how narrow and how curved the band is (`tight`, `curve`), its brightness on a light page and on a dark one (`brightness`, `dim`), the wake a band with colours of its own leaves, the line at its front and the specks of light in it (`wake`, `line`, `dots`; with `wake` at 0 that band is a crest like the palette's, its four colours run into one another), and how far a slide draws the page in (`drag`). Each is described in `glass-sweep.ts`. They are tuned together: change one at a time, and leave them alone if the turn already looks right. The motion is ported from glimm (glimm.dev, MIT); what was taken and what is different is written at the top of the file.

#### A turn of its own

One turn in an app can differ from the rest without touching `SWEEP`: `tune` takes any of its numbers for that call alone. This site's theme switch is such a turn. It is glimm's "Toggle the theme" (glimm.dev/demos/theme, MIT), with that demo's numbers: the page leans in all the way in 620 ms with nothing to wait on, the theme changes, and a narrower band takes 2.7 s to come down, with the new theme behind it. A `hold` that is no less than `strike` leaves nothing for a blow: the page then softens and the band comes up to strength with the lean itself. Two numbers exist for a turn like this one, and are off by default. `soft` lets the old page run into the new one under the band (in half-widths of the band, either side of its crest; 0 cuts the old page along the crest), which a turn between a light page and a dark one needs: a cut shows as a line there. `dusk` darkens the rest of the page a little while it leans in. `palette` is the cosine palette the band reads when `colors` is `null`.

```tsx
import { sweepFrom, sweepPage } from '@/components/liquid-glass/glass-sweep'

// glimm's theme demo: a quick lean with no blow, a narrow band, a soft edge.
const TURN = { gather: 620, hold: 1, strike: 1, snap: 440, release: 220, run: 2700, tight: 28, curve: 0.12, alpha: 1.1, brightness: 1.15, dim: 1.15, swell: 0.15, tones: 0, soft: 1.2, dusk: 0.09 }

function turnTheme(next: 'light' | 'dark', button: Element) {
  const change = () => document.documentElement.setAttribute('data-theme', next)
  if (!sweepPage({ ...sweepFrom(button, 'top'), tune: TURN, work: Promise.resolve(), change })) change()
}
```

#### API reference

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `sweepPage(options)` | `(options) => boolean` | — | Turns the page behind a wave. Returns `false` when nothing plays (reduced motion, no WebGL, no view transitions, a hidden page, or a sweep already on the screen): `change` is not called then. |
| `work` | `Promise<unknown>` | — | What the page waits on. The page stays as it is for as long as this takes, and the wave gathers and leaves when it settles. If it rejects, the page is let go and nothing turns. |
| `change` | `() => unknown` | — | Turns the page. It runs inside the view transition, so what it returns is waited for, 200 ms at most: a page that takes longer is not held under a still picture, and the wave runs over it once it is there. |
| `from` | `'top' \| 'bottom' \| 'left' \| 'right' \| 'center'` | `SWEEP.from (top)` | Where the wave comes from: a side of the screen, or `center`, a ring that opens from `at`, from under the control. |
| `colors` | `string[] \| null` | `SWEEP.colors (null)` | Four colours of your own (hex), read from the back of the wave to its front: deep, vivid, light, pale. `null` is the kit's palette. |
| `at` | `{ x: number; y: number }` | — | The point of the viewport the page leans in towards, in CSS px. `sweepFrom` gives where the wave comes from: the place on that side of the screen in line with the control, or the control's middle for `center`. |
| `keep` | `Element` | — | The element that was pressed: it is left as it is, live, while the page leans in around it, and takes no press until the turn is over. `sweepFrom` gives the control, or the box around it marked `data-sweep-keep`. |
| `under` | `Element \| null` | `keep` | What a ring (`center`) comes out from under: the wave goes around it, and it stays in front until the ring has left it behind. `sweepFrom` gives the control itself. `null`: nothing is kept clear, and the ring crosses what was pressed too (for clear glass, which would otherwise be a hole in the wave). |
| `span` | `number` | — | How far the lean reaches, in CSS px. Default: the shorter side of the screen. `sweepFrom` stops it short of anything above the control marked `data-sweep-above`. |
| `above` | `number` | — | A line of the viewport the lean does not reach above, in CSS px from its top: what runs by itself up there (a marquee) is left alone. `sweepFrom` gives the bottom of anything above the control marked `data-sweep-above`. |
| `tune` | `Partial<typeof SWEEP>` | — | Numbers of `SWEEP` for this turn alone (see "A turn of its own"). `from` and `colors` win over it. |
| `sweepFrom(control, from?)` | `(Element, from?) => { at, keep, under, span, above, from }` | — | What a sweep from a control is given, ready to spread into `sweepPage`. The point is where the wave comes from: on a side, the place of that side in line with the control; with `center`, the control's middle, or for a slide the far end of its track, where the slide ended. |
| `pullPage(slider, from?)` | `(Element, from?) => () => void` | — | The page leans in as a slide is pulled, before its sweep; `slider` is the element with `role="slider"`. Returns what stops it. |
| `warmSweep(control?, from?)` | `(Element?, from?) => () => void` | — | Makes what the first sweep needs ahead of it, while the page is idle: the lean's picture of the page and the shaders of the lean and of the wave. Made as they are first needed, they are made in the middle of the gesture, and the first turn drops frames a repeat does not. `pullPage` calls it by itself, `SWEEP.warm` ms after it is called (0: never); call it yourself for a sweep that starts from a button. Returns what stops it. |
| `SWEEP` | `object` | — | The defaults every sweep reads as it begins: `from`, `colors`, and the numbers of the turn (see above). |

Source: https://liquidglass.onemorethink.dev/docs/sweep

---

## Building blocks and other exports (not pages of their own)

These ship inside the components above. Use them only as the docs say (GlassLens for your own tabs markup, GlassPopup for your own popup, GlassLayer for a custom glass host).

### `glass-layer.tsx` — GlassLayer, GlassStyles, GlassSwap, GlassReveal

The canvas glass drawn behind a host element (`data-glass-host`). The first child of a host. All components are built on it. Documented inside the Button/Card pages; never a page of its own.

```ts
export type GlassMaterial = 'clear' | 'tinted'

export type GlassDroplet = 'none' | 'apart' | 'merged'

/**
 * Fine-tuning of the glass. Read on every frame: changing a value redraws the glass without
 * rebuilding it, so it can follow a slider. Colours and frost apply to clear glass.
 */
export type GlassOptics = {
  /** Tint colour, any CSS colour. Default: white on a light page, black on a dark one. */
  tintColor?: string
  /** A line just inside the rim: its colour, opacity (0–1, default 0: none) and width in px (default 1). */
  borderColor?: string
  borderAlpha?: number
  borderWidth?: number
  /** An outline on the very edge of clear glass, outside that line: its colour (default black), opacity (0–1, default 0: none) and width in px (default 1). */
  outlineColor?: string
  outlineAlpha?: number
  outlineWidth?: number
  /** With `blur`: how much of the frost shows over the sharp bend (0–1, default 1). */
  frostMix?: number
  /** With `blur`: × the frost at the rim, where the glass bends (default 1). */
  frostEdge?: number
  /** Saturation of what shows through the glass (default 1; 1.5 = more vivid, 0 = grey). */
  saturation?: number
  /** Without frost: blur of the clear glass in its middle and at its rim, in mip levels (default 0.35 and 2.2). */
  clearBlur?: number
  clearBlurEdge?: number
  /** The bend at the rim, × the kit's own (default 1). */
  refraction?: number
  /**
   * How the rim bends. `edge` (default): along the rim, as deep as the bevel. `radial`: towards
   * the centre, by 6.5% of the viewport × `refraction`, fading over half the glass (`bendCurve`
   * sets how fast, `bendDepth` how far), and the frost blurs the bent picture: the SVG card's rim.
   * `bezel`: straight in from the rim, as light bends through a rounded bezel (Glisse's glass,
   * github.com/0kzh/glisse, MIT). `bendDepth` is then the bevel's width as a share of half the
   * glass's shorter side (0–1; 1 is a dome: a lens; left out: 0.3 of the shorter side, 36px at
   * most), `refraction` how far the rim bends as a share of that width (default 2; half of it is
   * the pull at the very edge; below 0 it bends the other way), `dispersion` how far the colours
   * split (default 0.6) and `zoom` how much the middle magnifies. `bendCurve` and `magnify` are unused.
   */
  bendMode?: 'edge' | 'radial' | 'bezel'
  /** × how far in from the rim the bend reaches (default 1). */
  bendDepth?: number
  /** How sharply the bend falls off from the rim inwards, an exponent (default 1.6; higher = tighter to the rim). */
  bendCurve?: number
  /** Colour split at the rim (default 0.12). */
  dispersion?: number
  /** Magnification of the middle (default 0). */
  magnify?: number
  /** With `bendMode: 'bezel'`: how many times larger the glass shows what is behind it, about its centre (default 1). */
  zoom?: number
  /** With `bendMode: 'bezel'`: the light on the rim, 0–1 (default 0): a white line 1.2px wide, lit from the upper left and, as its echo, the lower right. */
  rimShine?: number
  /** Light on the glass, all of it (default 1). */
  light?: number
  /** × the rim light (default 1) and × its line's thickness (default 1). */
  rim?: number
  rimWidth?: number
  /** × the width of the bevel that shades the rim (default 1). */
  bevel?: number
  /** × the fresnel glow, inner shading, top reflection and warm caustic (each default 1). */
  fresnel?: number
  inner?: number
  reflection?: number
  caustic?: number
  /** Clear glass: × what the rim mirrors of the page around it, where a colourful neighbour lights the rim that faces it (default 1, 0 = nothing). Tinted glass mirrors nothing. */
  mirror?: number
  /** The rim light leans towards the cursor (default true). */
  cursorLight?: boolean
  /** The drop shadow: × its strength, softness and offset (each default 1). */
  shadow?: number
  shadowSoftness?: number
  shadowOffset?: number
  /** `true`: the drop shadow begins right at the glass's edge, as a card's does. By default it comes up a little way off the edge. */
  shadowFlush?: boolean
  /** Dark glass (on a dark page): its own tint cover (in place of `tint`), tint colour (in place of black; `tintColor` still wins) and rim line. Unset values follow the rest. */
  dark?: { tint?: number; tintColor?: string; borderColor?: string; borderAlpha?: number; outlineColor?: string; outlineAlpha?: number }
}

export type GlassLayerProps = {
  /**
   * `clear`: transparent glass that bends the page behind it (default).
   * `tinted`: glass painted in the host's own CSS background colour, with light and shadow.
   */
  material?: GlassMaterial
  /**
   * The host's `[data-glass-drop]` child as a gooey droplet: `apart` (separated; it melts in
   * while pressed) or `merged` (one body). Changing it animates the split or the merge. Default `none`.
   */
  droplet?: GlassDroplet
  /** Clear glass: how much of the tint covers the backdrop (0 = invisible, 1 = solid). */
  tint?: number
  /** Clear glass: frost the backdrop with a blur of this many px, like CSS `blur()` (default 0: sharp). */
  blur?: number
  /** Clear glass: CSS selector of the ancestor whose content is refracted (default: the page). */
  backdrop?: string
  /** Clear glass: repaint the backdrop every frame (for animated content behind the glass). */
  live?: boolean
  /**
   * Clear glass that travels or grows over a still page (an accordion's tiles): the picture of
   * the page is taken this many px wider on every side, and the glass keeps reading from it
   * for as long as it stays inside, instead of picturing the page again on every frame it
   * moves. Default 0: a picture the size of the glass. Glass that only travels one way takes its
   * room that way alone (`{ y: 256 }`: up and down, as a stack of tiles does): the picture is that
   * much smaller. Glass that travels sideways but keeps its width (a toast under a swipe) says
   * `fixedWidth`: its canvas then ends 8 px past the glass, with no columns to spare beside it.
   */
  slack?: number | { x?: number; y?: number; fixedWidth?: boolean }
  /** Clear glass: CSS selector of elements left out of what it bends (glass that moves alongside it). */
  except?: string
  /** Listen for hover/press on this ancestor instead of the host (e.g. a whole card link). */
  trigger?: string
  /** Turn the glass off and keep the host's CSS look. */
  disabled?: boolean
  /** Swell on hover and grow when pressed (default). `false` keeps the glass still under the pointer. */
  swell?: boolean
  /**
   * Change it (a counter) and the glass answers once: it swells as if hovered and pressed for a
   * moment. Meanwhile the host has `--glass-bend`, for content that
   * stretches with it (`scale: var(--glass-bend, 1)`). Nothing happens on mount, or under reduced motion.
   */
  pulse?: unknown
  /** How long a pulse stays swollen before it lets go, in seconds (default 0.16: a nod). */
  pulseHold?: number
  /**
   * Hold the glass and drag: it follows the pointer a little way through a rubber band (small glass
   * from where it was pressed, larger glass once the pointer is past its edge), stretches along the
   * pull and thins across it, and swings back like gel when let go. The host is moved and scaled
   * with CSS `translate` and `scale`, content included. Default `true`; `false` keeps the glass in
   * its place. Glass that does not swell (`swell={false}`) is never pulled.
   */
  pull?: boolean
  /**
   * Shade the glass as if it were this tall, in px (default: its own height). Glass that grows
   * (GlassSearch's field opening into its results) keeps the rim, the bend and the shadow of the
   * height it has at rest.
   */
  restHeight?: number
  /** Fine-tuning: tint colour, a rim line, frost mix, bend, light and shadow (see GlassOptics). */
  optics?: GlassOptics
}

/**
 * Lights the glass layer of this host once, at its centre, with no press behind it: for glass
 * that has landed by itself (an item that has opened). A button takes the light of a press, a
 * surface the soft light of a choice (the engine's rule, above GLOW). Nothing where there is no glass.
 */
export const lightGlass = (host: Element) => lightOf.get(host)?.()

/**
 * Asks for a picture of the page once things have come to rest (SETTLE): `take` runs when no
 * glass with room in its picture still moves and no other glass has just taken its own. `hold`
 * is given the timer each time one is set, and 0 once `take` has run: clear it to call the
 * picture off. (GlassPopup's surfaces ask through it too: one queue for the page.)
 */
export function whenSettled(hold: (timer: number) => void, take: () => void)

/** The CSS the glass relies on. Rendered once per page by <GlassStyles /> (React 19 dedupes it). */
export const GLASS_CSS = `

/**
 * What a button says or shows, changing as it does in every glass button: when it becomes
 * something else, plain text comes in letter by letter, each letter out of a blur and the dark,
 * and anything else (an icon) rises in as one piece out of a soft blur. Nothing plays for what
 * was there from the start, and until the first change the children are rendered as they are.
 * GlassButton and GlassButtonGroupItem wrap their label and their icon in it; use it for a label
 * of your own that changes inside glass.
 */
/** A component's tempo, as React state: its own `tempo`, else the page's (setGlassTempo), kept up to date. */
export function useGlassTempo(own?: GlassTempo): GlassTempo

export function GlassSwap({ children }: { children?: ReactNode })

/**
 * How a button changes between its icon and its word (GlassReveal): 320 ms that begin as gently
 * as they end, as the buttons of a notification centre do. (An ease-out of the same length is
 * four fifths over in its first 120 ms, and reads as a snap.) Put it on whatever else of the
 * button changes with it: its padding.
 */
export const GLASS_REVEAL = 'duration-[320ms] ease-[cubic-bezier(0.4,0,0.6,1)] motion-reduce:transition-none'

/**
 * An icon that opens into its word, and back: the other way something changes inside a glass
 * button (GlassSwap is the first). The button grows or shrinks to what it shows (the word is
 * measured) and its far edge cuts the word; nothing slides.
 * - `keep`: the icon stays where it is and the word comes in beside it, out of nothing.
 *   `--glass-open: 1` on anything around it keeps the word shown whatever `shown` says: set it
 *   from a breakpoint, and a button has its word where there is room and shows it when asked
 *   where there is not.
 * - Otherwise the word takes the icon's place: the two lie one over the other at the button's
 *   leading edge and fade through each other, as the buttons of a notification centre do.
 * Hand it `shown` from something a GlassSwap around it does not read (state of its own, a
 * context): a GlassSwap builds what it holds anew when that is given something else, and a face
 * built anew has nothing to change from.
 */
export function GlassReveal({ word, shown, keep = false, children }: { word: ReactNode; shown: boolean; keep?: boolean; children?: ReactNode })

/**
 * Glass that CSS moves (a button that grows pushes the ones beside it) is told nothing: for as
 * long as anything under `root` moves, every glass host in it is measured at the start of the
 * engine's frame, before the glass draws, and one that changed is told (`glass-measure`), so it
 * is drawn where it is on that same frame. A quarter of a second after the last of them came to
 * rest, the measuring stops. Call it when the move begins.
 */
export function followGlass(root: Element)

/** Injects GLASS_CSS once (React 19 hoists and dedupes `<style href precedence>`). */
export function GlassStyles()

export function GlassLayer({
  material = 'clear',
  droplet = 'none',
  tint = 0.6,
  blur = 0,
  backdrop,
  live = false,
  slack = 0,
  except,
  trigger,
  disabled = false,
  swell = true,
  pulse,
  pulseHold,
  pull = true,
  restHeight,
  optics,
}: GlassLayerProps)

export default GlassLayer
```

### `glass-lens.tsx` — GlassLens

Travelling lens for your own Radix Tabs / radiogroup markup (documented on the Tabs page, "Your own markup").

```ts
export type GlassLensProps = {
  /** The selected value (any change slides the lens). `null` = nothing selected. */
  value: string | number | null
  /** Drag axis. Omit to follow `aria-orientation` / `data-orientation` on the container, or the options' layout. */
  orientation?: 'horizontal' | 'vertical'
  disabled?: boolean
}

export function GlassLens({ value, orientation, disabled = false }: GlassLensProps)

export default GlassLens
```

### `glass-popup.tsx` — GlassPopupAnchor, GlassPopupSurface, GlassPopupText, useGlassPopup

Makes a popup one body with its control: `stretch` (neck), `morph` (over the control), `grow` (grown out of it). Documented on the Select/Popover/Menu pages ("Your own popup/surface").

```ts
/**
 * The same glass as a GlassCard's props, for a card that belongs to a surface and lies beside it
 * (a menu's submenu): `<GlassCard {...SURFACE_CARD} />`.
 */
export const SURFACE_CARD: { tint: number; blur: number; optics: GlassOptics } = {
  tint: CARD.tint,
  blur: CARD.blur,
  optics: {
    borderColor: '#000000',
    borderAlpha: LINE.alpha,
    borderWidth: LINE.width,
    frostMix: CARD.frostMix,
    frostEdge: CARD.frostEdge,
    saturation: CARD.saturation,
    bendDepth: CARD.bendDepth,
    bendCurve: CARD.bendCurve,
    dark: { tintColor: '#000000', borderColor: '#ffffff', borderAlpha: LINE.darkAlpha },
  },
}

export type GlassPopup = ReturnType<typeof createMorph>

/**
 * How the surface comes out. `stretch`: it swells out of the control and holds on by a neck that
 * thins and snaps. `morph`: the control itself becomes the surface, which then lies over it (give
 * the content a negative `sideOffset`, the control's height). `grow`: the control's glass grows
 * into the surface wherever it lies (below, above or beside the control) and shrinks back.
 */
export type GlassPopupOpening = 'stretch' | 'morph' | 'grow'

/**
 * With `opening: 'morph'`, which way the surface comes into place. `top`: the control is thrown
 * down and the surface comes down from above. `bottom`: the other way up.
 */
export type GlassPopupFrom = 'top' | 'bottom'

/**
 * Classes that centre a popup over its control, whatever the control's height: UI SDK keeps that
 * height on the content (`--anchor-height`), so it is pulled back by half of it and then by half
 * of its own height. Always with a transform: UI SDK places the box as if it had none, while a
 * margin it would take for its own error and undo the moment the control moves (a hover's swell).
 */
export const OVER_CENTER =
  '[position-try-fallbacks:none]! data-[side=bottom]:-translate-y-1/2 data-[side=top]:translate-y-1/2 data-[side=bottom]:[transform:translateY(calc(var(--anchor-height)*-0.5))] data-[side=top]:[transform:translateY(calc(var(--anchor-height)*0.5))]'

/**
 * The popup a control inside may anchor: GlassDropdownMenu provides it, and a GlassButtonGroup
 * under it becomes the anchor, so the menu swells out of the whole group.
 */
/**
 * And classes that lay a popup edge on edge with its control, growing away from it: pulled back
 * by the control's whole height, from whichever side it landed on.
 */
export const OVER_EDGE = 'data-[side=bottom]:[transform:translateY(calc(var(--anchor-height)*-1))] data-[side=top]:[transform:translateY(var(--anchor-height))]'

export const GlassPopupContext = createContext<GlassPopup | null>(null)

/** The surface's share of the glass: the first child of the popup's content. */
export function GlassPopupSurface({ popup: morph }: { popup: GlassPopup })

/** The anchor's share of the glass: the first child of the control that opens the popup. */
export function GlassPopupAnchor({ popup }: { popup: GlassPopup })

/**
 * The label of a morphing control, coming back letter by letter the moment the surface is back in,
 * with the control's swell. `delay` (seconds) starts it that much later. Read aloud as one string.
 */
export function GlassPopupText({ children, delay = 0, className }: { children: string; delay?: number; className?: string })

/** A control's children, each plain text among them in GlassPopupText: its label comes back letter by letter. */
export const spellLabel = (children: ReactNode) => Children.map(children, (child) => (typeof child === 'string' && child.trim() ? <GlassPopupText>{child}</GlassPopupText> : child))

/** One gooey popup: hand the result to its GlassPopupAnchor and GlassPopupSurface. `matchWidth` keeps the surface as wide as the anchor; `opening` picks the motion (see GlassPopupOpening) and `from` the way a morphing surface comes in (see GlassPopupFrom). */
export function useGlassPopup({ matchWidth = false, opening = 'stretch', from = 'top', tempo }: { matchWidth?: boolean; opening?: GlassPopupOpening; from?: GlassPopupFrom; tempo?: GlassTempo } = {}): GlassPopup
```

### `glass-counter.tsx` — GlassCounter, REEL

Number whose digits roll on drums; **not glass**. Value beside RangeSlider's label.

```ts
export type GlassCounterProps = {
  value: number
  /** The drum turns the way the value went (a slider). Without it, always onward (a counter). */
  follow?: boolean
  /** As Intl.NumberFormat takes them. */
  locales?: Intl.LocalesArgument
  format?: Intl.NumberFormatOptions
  className?: string
}

export function GlassCounter({ value, follow = false, locales, format, className }: GlassCounterProps)

export default GlassCounter
```

Long constants (read in the file; the engine ones are reproduced in `engine-and-tokens.md`): `REEL` (const, line 29, 45 lines).

### `glass-gather.ts` — gatherPage, leanPage, warmLean, canGather, GATHER

The page leans in / gathers towards a point (own WebGL2 context). Used by Toast and sweep.

```ts
/**
 * The lean and the ripple. `span` is the length the field is measured by, in CSS px (glimm: the
 * shorter side of its box): the lean is strongest 0.45 × span from the point and the field ends
 * `reach` × span from it, where the page is no longer moved. `in` is how long the page leans in,
 * `release` how long it takes to let go, `run` how long the crest takes to reach the end of the
 * field (all ms). `peek` is where the crest starts, as a share of the reach, and `tight` how
 * narrow it is (its half-width is half the reach over the root of it).
 * How hard the page moves: `pull` is the share of its distance from the point a place is read
 * further out by, at the point itself, and `falloff` the share of the span over which that fades
 * to 1/e; `haze` is the blur of the ring around the point (a toast asks for a wider one of its
 * own, `haze` in the options), `crest` and `trough` how far the
 * ripple pushes the page on and pulls it back, `wake` the blur behind the crest and `split` how
 * far apart the colours are read at it (all CSS px on a span of 600 or more, less on a shorter one).
 * Read as each gather begins (the times on every frame), so /toast-lab can tune them.
 */
export const GATHER = {
  span: 420,
  reach: 1.15,
  in: 360,
  release: 220,
  run: 1100,
  ramp: 140,
  ringIn: 120,
  peek: 0.08,
  tight: 28,
  pull: 0.16,
  falloff: 0.45,
  haze: 16,
  crest: 22,
  trough: 8,
  wake: 14,
  split: 2,
}

export type GatherOptions = {
  /** The length the field is measured by, in CSS px (default 420): the page leans most 0.45 × this from the point, and is left alone past 1.15 × this. */
  span?: number
  /** Elements left out of the picture of the page, with everything inside them (what is arriving, and what it arrives in). `data-glass-skip` already is. */
  skip?: (element: Element) => boolean
  /** An element left as it is, live, with the page leaning in around it: what was pressed, when it draws itself (glass is in no picture of the page). It is followed where it goes and as it changes size. */
  keep?: Element
  /**
   * How far in from `keep`'s edge the picture of the page fades out, in CSS px (default 0: it ends
   * at the edge). For a `keep` that is a box of empty room around the glass: what the glass casts
   * into that room (a shadow, the halo of a lit thumb) then fades towards the box's edge, where
   * the picture would cut it off on a line. Never more than the room: the picture would lie over the glass.
   */
  soft?: number
  /** A line of the viewport the field does not reach above (CSS px from its top): what runs by itself up there (a marquee) is left out of the picture, and is not covered by it. */
  above?: number
  /** The blur of the ring around the point, in CSS px (default `GATHER.haze`): a toast asks for a wider one. */
  haze?: number
}

/** Whether the page can be gathered here and now: not under reduced motion, not on a hidden page, and with WebGL2. */
export function canGather()

/**
 * Gathers the page towards a point of the viewport (CSS px), then lets it go. One gather at a
 * time: a second one takes over from the first where the first had the page. Returns what ends
 * it at once, or `null` when nothing was started (reduced motion, no WebGL2, a hidden page).
 */
export function gatherPage(point: { x: number; y: number }, options: GatherOptions = {}): (() => void) | null

/**
 * What a lean makes the first time it is asked for, made ahead of it while nothing moves: the
 * field's context and program, the storage of its picture, and one picture of the page (which
 * also reads the page's fonts and icons for the first time). Nothing is put on the page: the
 * field is taken away again in the same task. A lean that begins later takes its own picture as
 * always: this one is thrown away. Nothing happens while a gather is on the page.
 */
export function warmLean(point: { x: number; y: number }, options: GatherOptions = {}): void

export type PageLean = {
  /**
   * How far in the page is, and how soft the ring around the point is (0 to 1; as far as the page
   * is in, when left out). 1 is as far as a gather takes the page; up to 2 is further in still.
   */
  lean: (gather: number, haze?: number) => void
  /**
   * The crest of the ripple, on its caller's clock: how far out of the point it is, as a share of
   * the field (0 to 1), and how strong (0: none; 1: a gather's own).
   */
  ripple: (along: number, strength: number) => void
  /** The picture is not taken again from here on: the page under it is about to change. */
  still: () => void
  /** The field is taken away at once. */
  end: () => void
  /** The field itself, for a caller that has to place it among layers of its own (a view transition). */
  canvas: HTMLCanvasElement
}

/**
 * The lean alone, for as long as its caller says and as far: for a page that waits on something
 * it was asked for, where the caller keeps the time (on the engine's frame, as this draws there).
 * No ripple follows it unless its caller runs one (`ripple`). It starts flat, and ends on a scroll
 * or a new size as a gather does.
 */
export function leanPage(point: { x: number; y: number }, options: GatherOptions = {}): PageLean | null
```

### `dom-snapshot.ts` — drawDom, drawAround

Paints the DOM into Canvas2D so the lens can refract the page.

```ts
export type DomSnapshotOptions = {
  /**
   * The viewport point that lands on the context's origin, in CSS px.
   * Pass a `getBoundingClientRect()` result; only `left` and `top` are read.
   */
  origin: { left: number; top: number }
  /** Visit only elements whose box intersects this viewport rectangle. */
  region?: { left: number; top: number; right: number; bottom: number }
  /**
   * Fixed and sticky elements are painted only where they reach this viewport rectangle (default:
   * wherever they reach the region). For a picture taken wider than what is read from it now: what
   * is pinned to the viewport is no part of the page around, and would be left behind by a scroll.
   */
  pinnedIn?: { left: number; top: number; right: number; bottom: number }
  /** Return true to leave an element and everything inside it out. */
  skip?: (element: Element) => boolean
  /** Called when an image or an SVG that was not ready has loaded: draw again. */
  onStale?: () => void
  /** Any string that changes when icon colours may have changed, such as the theme name. */
  cacheKey?: string
  /**
   * Filled in by the walk, for a caller that wants to know whether its picture survives a scroll:
   * `pinned` gets every fixed or sticky element met, `touched` says one of them reaches the region,
   * and `loose` that something painted may move by itself (an animation, an inline transform, a fixed background).
   */
  found?: { pinned: Element[]; touched: boolean; loose: boolean }
}

export function drawDom(ctx: CanvasRenderingContext2D, root: Element, options: DomSnapshotOptions)

/**
 * Paints what surrounds a box of the viewport, `reach` px past it on every side, with the box's
 * top-left on the context's origin: what a glass rim mirrors (`GlassLens.reflection`).
 */
export function drawAround(
  ctx: CanvasRenderingContext2D,
  root: Element,
  box: { left: number; top: number; width: number; height: number },
  reach: number,
  options: Pick<DomSnapshotOptions, 'skip' | 'onStale'>,
)
```

### `glass-wave-model.ts` — wave model

Geometry/particles of the sweep wave.

```ts
export type WaveType = 'vertical' | 'horizontal' | 'center'

export type RGB = [number, number, number]

export interface Palette {
  colors: RGB[]
  /** The fringe riding ahead of the front. */
  ahead: RGB
  /** The fringe trailing behind it. */
  behind: RGB
}

export type PaletteName = 'colorful' | 'green' | 'ocean' | 'sunset' | 'mono'

export const PALETTES: Record<PaletteName, Palette> = {
  colorful: {
    colors: [
      [255, 201, 21],
      [126, 196, 255],
      [180, 40, 230],
      [235, 100, 160],
      [255, 176, 122],
      [154, 160, 255],
      [127, 217, 238],
    ],
    ahead: [255, 122, 182],
    behind: [90, 190, 255],
  },
  green: {
    colors: [
      [53, 186, 0],
      [140, 235, 90],
      [0, 196, 110],
      [190, 250, 130],
      [40, 160, 60],
      [110, 225, 160],
      [90, 210, 40],
    ],
    ahead: [196, 255, 120],
    behind: [0, 150, 70],
  },
  ocean: {
    colors: [
      [40, 120, 255],
      [90, 200, 255],
      [20, 80, 200],
      [120, 230, 240],
      [60, 150, 255],
      [150, 180, 255],
      [0, 180, 220],
    ],
    ahead: [150, 230, 255],
    behind: [30, 70, 220],
  },
  sunset: {
    colors: [
      [255, 140, 60],
      [255, 90, 120],
      [255, 200, 80],
      [240, 70, 90],
      [255, 170, 120],
      [220, 90, 200],
      [255, 120, 80],
    ],
    ahead: [255, 220, 120],
    behind: [200, 60, 160],
  },
  mono: {
    colors: [
      [240, 240, 245],
      [200, 205, 215],
      [255, 255, 255],
      [170, 175, 190],
      [225, 228, 235],
      [190, 195, 205],
      [245, 245, 250],
    ],
    ahead: [255, 255, 255],
    behind: [160, 165, 180],
  },
}

/** One colour, lighter ahead of the front and deeper behind it (DistortionWavePalette.single). */
export function singlePalette(c: RGB): Palette

export type Appearance = 'light' | 'dark'

export const LIGHT_PALETTES: Record<PaletteName, Palette> = {
  colorful: {
    colors: [
      [255, 186, 0],
      [70, 160, 255],
      [180, 40, 230],
      [235, 90, 150],
      [255, 140, 80],
      [120, 110, 255],
      [40, 190, 220],
    ],
    ahead: [235, 90, 150],
    behind: [70, 160, 255],
  },
  green: {
    colors: [
      [53, 186, 0],
      [40, 160, 60],
      [0, 196, 110],
      [90, 210, 40],
      [0, 150, 70],
      [60, 200, 120],
      [70, 180, 20],
    ],
    ahead: [53, 186, 0],
    behind: [0, 150, 70],
  },
  ocean: {
    colors: [
      [40, 120, 255],
      [20, 80, 200],
      [60, 150, 255],
      [0, 140, 220],
      [30, 70, 220],
      [90, 130, 255],
      [0, 160, 230],
    ],
    ahead: [60, 150, 255],
    behind: [30, 70, 220],
  },
  sunset: {
    colors: [
      [255, 140, 60],
      [255, 90, 120],
      [240, 150, 40],
      [240, 70, 90],
      [255, 120, 80],
      [220, 90, 200],
      [235, 100, 60],
    ],
    ahead: [255, 140, 60],
    behind: [200, 60, 160],
  },
  mono: {
    colors: [
      [150, 154, 162],
      [120, 124, 134],
      [175, 178, 186],
      [105, 109, 118],
      [140, 144, 152],
      [165, 168, 176],
      [128, 132, 140],
    ],
    ahead: [175, 178, 186],
    behind: [100, 104, 112],
  },
}

/** One colour for a light surface: no pale tint ahead of the front. */
export function lightSinglePalette(c: RGB): Palette

export function lightPalette(p: Palette): Palette

export const LIGHT = { colour: 0.6, blur: 0.35, trail: 0.5 }

export function lightStyle(s: WaveStyle): WaveStyle

export function hexToRgb(hex: string): RGB

export function rgbToHex(c: RGB): string

export interface WaveStyle {
  type: WaveType
  // Timing
  anticipation: number
  travel: number
  launchGap: number
  linger: number
  rimFade: number
  returnSpeed: number
  /** The front's travel curve, as CSS cubic-bezier(easeX1, easeY1, easeX2,
      easeY2). Left out, it is (0.22, 1, 0.36, 1). */

/** The tuned defaults for a type, as DistortionWaveStyle(type:). */
export function defaultStyle(type: WaveType): WaveStyle

export function duration(s: WaveStyle): number

/** CSS cubic-bezier(), solved by halving as the Swift easing does. */
export function bezierEase(x1: number, y1: number, x2: number, y2: number)

export const smooth = (a: number, b: number, x: number) => {
  const t = Math.min(Math.max((x - a) / (b - a), 0), 1)
  return t * t * (3 - 2 * t)
}

export interface Rect {
  x: number
  y: number
  w: number
  h: number
}

export interface Point {
  x: number
  y: number
}

export interface Front {
  ox: number
  oy: number
  tilt: number
  spine: number
  radius: number
  moved: number
  squash: number
  time: number
  energy: number
  swell: number
  width: number
  height: number
  gravity: number
  glow: number
  clearRadius: number
  hairClearRadius: number
  rim: number
  sparkle: number
  flying: number
  launched: boolean
  hasCleared: boolean
  ring: boolean
  sideways: boolean
  hold: number
}

/** A front to hand to `waveFront` as `out`, and keep for the next frame. */
export function newFront(): Front

export const COVER_ZONE = 60

export function waveFront(progress: number, source: Rect, width: number, height: number, style: WaveStyle, focus?: Point | null, out?: Front): Front

export const LUMPS = 7

/** Fills and returns a shared buffer: read it before the next call. */
export function rimLumps(time: number, width: number, height: number, cornerRadius: number, pulse: number): Float32Array

export interface Particle {
  index: number
  column: number
  heading: number
  pace: number
  drift: number
  sway: number
  swayRate: number
  twinkleRate: number
  phase: number
  life: number
  size: number
  brightness: number
  hop: number
  hopOffset: number
}

export function makeParticles(style: WaveStyle): Particle[]

/** A particle's place and opacity. */
export interface Spot {
  x: number
  y: number
  a: number
}

export function particleAt(p: Particle, front: Front, source: Rect, style: WaveStyle, out: Spot = { x: 0, y: 0, a: 0 }): Spot

export function oklab(c: RGB): [number, number, number]
```

### `glass-wave-renderer.ts` — WaveRenderer

GLSL renderer of the sweep wave.

```ts
export interface DotBuffer {
  data: Float32Array
  count: number
}

export interface RendererOptions {
  /** Draw over a page: the canvas stays clear wherever the wave leaves the
      pixels alone, so the DOM underneath shows through. Default false. */
  alpha?: boolean
}

/** Which of the two screens a picture is for. */
export type ScreenSlot = 'content' | 'revealed'

export interface FrameOptions {
  /** The least share of every pixel the canvas owns, 0–1. At 1 the canvas is
      the whole picture; at 0 it covers only what the wave changes. Defaults
      to 1 for an opaque renderer and 0 for one over a page. */
  floor?: number
  /** Scales the lens and the blur, 0–1 — to ease them in when a screen
      arrives after the wave has started. Default 1. */
  gain?: number
  /** Circular corners, as CSS draws them, rather than an iOS screen's
      continuous ones. Default false. */
  round?: boolean
  /** One screen on both sides of the wave, whatever was given for the
      revealed one. Default false. */
  same?: boolean
  /** Drawn on a light surface: the edge line and the particles near-black
      rather than white, and no near-white core behind the front. Pair it with
      `lightStyle`. Default false. */
  light?: boolean
  /** Ours: how far behind the front the canvas lets go of the revealed screen, in points (the
      page under it is that screen already). Default 0: it keeps all of it. */

export class WaveRenderer { …
```

### `controls/Icon.tsx` — Icon, iconNames, iconShapes

Tiny built-in SVG icon set for RangeSlider start/end icons.

```ts
export const iconNames = [
  'sun',
  'moon',
  'plus',
  'minus',
  'check',
  'close',
  'search',
  'arrow-right',
  'chevron-down',
  'settings',
  'bell',
  'volume',
  'sparkle',
] as const

export type IconName = (typeof iconNames)[number]

// 24 × 24 stroke paths; circles are [cx, cy, r]. Shared with canvas drawing (glass/draw.ts).
export const iconShapes: Record<IconName, { paths: string[]; circles?: [number, number, number][] }> = {
  sun: {
    circles: [[12, 12, 4]],
    paths: ['M12 2.5v2M12 19.5v2M4.6 4.6l1.4 1.4M18 18l1.4 1.4M2.5 12h2M19.5 12h2M4.6 19.4 6 18M18 6l1.4-1.4'],
  },
  moon: { paths: ['M20.5 14.2A8.5 8.5 0 0 1 9.8 3.5a8.5 8.5 0 1 0 10.7 10.7Z'] },
  plus: { paths: ['M12 5v14M5 12h14'] },
  minus: { paths: ['M5 12h14'] },
  check: { paths: ['m5 12.5 4.5 4.5L19 7.5'] },
  close: { paths: ['M6 6l12 12M18 6 6 18'] },
  search: { circles: [[11, 11, 6.5]], paths: ['m16 16 4.5 4.5'] },
  'arrow-right': { paths: ['M4.5 12h15M13.5 6l6 6-6 6'] },
  'chevron-down': { paths: ['m6 9 6 6 6-6'] },
  settings: {
    circles: [[12, 12, 3]],
    paths: [
      'M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.6 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.6a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1Z',
    ],
  },
  bell: { paths: ['M18 8.5a6 6 0 1 0-12 0c0 7-3 8.5-3 8.5h18s-3-1.5-3-8.5Z', 'M13.7 20.5a2 2 0 0 1-3.4 0'] },
  volume: { paths: ['M11 5 6 9H2.5v6H6l5 4V5Z', 'M15.5 8.5a5 5 0 0 1 0 7M18.5 5.5a9 9 0 0 1 0 13'] },
  sparkle: { paths: ['M12 3c.6 4.6 2.4 6.4 7 7-4.6.6-6.4 2.4-7 7-.6-4.6-2.4-6.4-7-7 4.6-.6 6.4-2.4 7-7Z'] },
}

export type IconProps = {
  name?: IconName
  size?: number
  strokeWidth?: number
  className?: string
}

export function Icon({ name = 'sparkle', size = 15, strokeWidth = 2, className }: IconProps)

export default Icon
```

### `controls/shared.ts` — Theme, useSyncedState, focusRing, useElementSize

Shared helpers of Switch/Checkbox/RangeSlider.

```ts
/** Per-component theme override; omit it to follow the page (data-theme="dark" or class="dark"). */
export type Theme = 'light' | 'dark'

// Mirrors a prop into local state so a component stays interactive on the
// canvas without a handler, yet still follows the prop when it changes.
export function useSyncedState<T>(value: T, onChange?: (value: T) => void)

export const focusRing =
  'focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#3291FF]'

// Tracks an element's border-box size (0 × 0 until mounted).
export function useElementSize<T extends HTMLElement>()
```

### `controls/glass/useGlassCanvas.ts` — useGlassCanvas

Hook binding a control to the controls' runtime.

```ts
/**
 * Registers a canvas with the shared glass renderer. The spec is read fresh every
 * frame, so callers keep animation state in refs and simply return a new spec.
 */
export function useGlassCanvas(spec: GlassViewSpec)
```

### `controls/glass/runtime.ts` — getGlassRuntime

Controls' own WebGL2 renderer.

```ts
export type GlassViewSpec = {
  /** Canvas size in CSS px. */
  width: number
  height: number
  /** CSS px per design unit. */
  unit: number
  /** Advance animation; return true while anything still moves. */
  step?: (dt: number, reducedMotion: boolean) => boolean
  /** Paint both layers (contexts are cleared and scaled to CSS px) and return the lens. */
  draw: (bg: CanvasRenderingContext2D, fg: CanvasRenderingContext2D, tokens: GlassTokens, theme: GlassThemeName) => LensState
  /** 1 = foreground hides inside the clear lens so the refracted backdrop shows (segmented labels). */
  fgUnderLens?: number
  /** Rim highlight leans toward the cursor. Off = fixed studio lighting. */
  cursorLight?: boolean
  /** Redraw every frame even while nothing moves (the naive loop the site's demo compares against). */
  alwaysRender?: boolean
}

/** Running totals for one view: GPU passes and main-thread time spent in them. */
export type GlassViewStats = { renders: number; ms: number }

export type GlassViewHandle = {
  invalidate: () => void
  dispose: () => void
  stats: () => GlassViewStats
}

/** Lazily creates the shared renderer (client only). */
export function getGlassRuntime()
```

### `controls/glass/physics.ts` — PRESS, HOVER_X, HOVER_Y, sliderOptics, pressedLens

Springs and lens physics of the controls.

```ts
export type Spring = { x: number; v: number }

/** Damped spring toward `target` (omega = speed, zeta = damping ratio; 1 = critical). */
export function stepSpring(s: Spring, target: number, omega: number, zeta: number, dt: number)

/** The slider's press spring: pressSpeed 16, pressBounce 0.4. */
export const PRESS = { omega: 16, zeta: 0.6 }

/**
 * Hover swell springs. Width and height use different speeds and low damping, so they
 * overshoot out of phase and the glass wobbles like a drop of liquid as it grows.
 */
export const HOVER_X = { omega: 17, zeta: 0.42 }

export const HOVER_Y = { omega: 12, zeta: 0.34 }

export const lerp = (a: number, b: number, t: number) => a + (b - a) * t

export const saturate = (v: number) => Math.max(0, Math.min(1, v))

/** All lens values are in design units (the slider's 750 × 532 frame). */
export type LensState = {
  x: number
  y: number
  hx: number
  hy: number
  radius: number
  bevel: number
  refract: number
  mag: number
  disp: number
  blurCenter: number
  blurEdge: number
  frost: number
  rim: number
  caustic: number
  inner: number
  topRefl: number
  shadowOpacity: number
  shadowSoftness: number
  shadowOffset: number
  stretchX: number
  stretchY: number
  shiftX: number
  frostCenter?: string
  frostEdge?: string
  visible?: boolean
}

export type GlassOptics = {
  refraction: number
  restRefraction: number
  bevelWidth: number
  cornerRadius: number
  magnification: number
  dispersion: number
  blurCenter: number
  blurEdge: number
  frostBlur: number
  rimIntensity: number
  topReflection: number
  innerShading: number
  causticStrength: number
  shadowOpacity: number
  shadowSoftness: number
  shadowOffset: number
}

/** Defaults of the hero slider (params.ts). */
export const sliderOptics: GlassOptics = {
  refraction: 37,
  restRefraction: 6,
  bevelWidth: 62,
  cornerRadius: 126,
  magnification: 0,
  dispersion: 0.12,
  blurCenter: 0.35,
  blurEdge: 2.2,
  frostBlur: 4,
  rimIntensity: 0.55,
  topReflection: 0.3,
  innerShading: 0.1,
  causticStrength: 0.08,
  shadowOpacity: 0.12,
  shadowSoftness: 34,
  shadowOffset: 22,
}

/**
 * Morph between a small resting pill and the big pressed lens (engine applyPress).
 * `press` may overshoot 0…1 with the spring; `frost` is the resting frost amount.
 */
export function pressedLens(
  press: number,
  rest: { w: number; h: number },
  lens: { w: number; h: number },
  frostAtRest: number,
  o: GlassOptics = sliderOptics,
): Omit<LensState, 'x' | 'y' | 'stretchX' | 'stretchY' | 'shiftX'>
```

### `controls/glass/tokens.ts` — glassTokens

Light/dark colour set of the controls.

```ts
// Theme colors shared by every canvas glass control; light/dark match the hero slider.
export type GlassThemeName = 'light' | 'dark'

export type GlassTokens = {
  /** Page color the glass refracts where nothing is drawn beneath it. */
  surface: string
  track: string
  accent: string
  accentDeep: string
  frostCenter: string
  frostEdge: string
  text: string
  textMuted: string
  well: string
}

export const glassTokens: Record<GlassThemeName, GlassTokens> = {
  light: {
    surface: '#dedfe2',
    track: '#c6c5c9',
    accent: '#3291FF',
    accentDeep: '#02458f',
    frostCenter: '#f9fafc',
    frostEdge: '#e2e4e9',
    text: '#1d1d1f',
    textMuted: '#6e6e75',
    well: 'rgba(0, 0, 0, 0.055)',
  },
  dark: {
    surface: '#17181c',
    track: '#34353b',
    accent: '#3291FF',
    accentDeep: '#02458f',
    frostCenter: '#2a2c31',
    frostEdge: '#1c1d21',
    text: '#f5f5f7',
    textMuted: '#8d8d95',
    well: 'rgba(255, 255, 255, 0.06)',
  },
}

export function hexToRgb(hex: string): [number, number, number]
```

### `controls/glass/draw.ts` — roundRect, drawTrack, drawLabel, drawIcon, scaleOptics, fontFamily

Canvas2D drawing helpers.

```ts
export function roundRect(ctx: CanvasRenderingContext2D, x: number, y: number, w: number, h: number, r: number)

/** The page's font stack, so canvas labels match the DOM. */
export function fontFamily()

/** Slider-style track: flat inactive pill plus a flat accent fill ending at `fillEnd`. */
export function drawTrack(
  ctx: CanvasRenderingContext2D,
  o: {
    x: number
    y: number
    length: number
    height: number
    fillEnd: number
    track: string
    accent: string
    fillOpacity?: number
  },
)

export function drawLabel(
  ctx: CanvasRenderingContext2D,
  text: string,
  cx: number,
  cy: number,
  size: number,
  color: string,
  weight = 600,
)

/** Strokes one of the Icon set's 24 × 24 glyphs centered at (cx, cy). */
export function drawIcon(
  ctx: CanvasRenderingContext2D,
  shape: { paths: string[]; circles?: [number, number, number][] },
  cx: number,
  cy: number,
  size: number,
  color: string,
  strokeWidth = 2,
)

/** Scales the slider's spatial optics (designed for a 120-unit lens) to another lens height. */
export function scaleOptics<T extends
```

### `controls/glass/refractionMap.ts` — createRefractionMap, glassShapes

Unused helper at this commit.

```ts
export const glassShapes = ['rounded', 'rectangle', 'circle', 'ellipse'] as const

export type GlassShape = (typeof glassShapes)[number]

export type RefractionMap = {
  /** PNG data URL: R/G hold the x/y sample offset around 0.5. */
  href: string
  /** feDisplacementMap scale that decodes the offsets back to px. */
  scale: number
}

/**
 * Offsets follow the reference shader: -dir · strength · ratio⁸, where strength is a
 * fraction of `basis` (the reference used its full-window canvas).
 */
export function createRefractionMap(
  shape: GlassShape,
  width: number,
  height: number,
  radius: number,
  strength: number,
  basis: { width: number; height: number },
): RefractionMap | null
```

---

## Engine-level exports re-exported by the barrel (`index.ts`)

```ts
// Liquid Glass — glass components (React 19 + Tailwind CSS v4), drawn by one dependency-free engine.
// GlassButton and GlassTabs take their behaviour from UI SDK (@ui-sdk/core, @ui-sdk/react).
// Copy the whole `liquid-glass/` folder, or install with the shadcn CLI (see README).
//
//   GlassButton        press   — swells under the pointer, bends the page behind it
//   GlassActionButton  merge   — its arrow is a droplet that melts in when pressed, and stays
//   GlassTabs          travel  — the selection travels as a magnifying lens
//   GlassBadge         flow    — text flows through the glass
//   GlassSlideToConfirm drag  — drag the glass thumb to the end to confirm
//   GlassCard          hold    — a card of glass: holds your content, its rim bends what slides behind
//   GlassButtonGroup   share   — related actions share one body of glass
export { GlassButton, type GlassButtonProps, type GlassButtonSize } from './glass-button'
export { GlassActionButton, type GlassActionButtonProps, type GlassActionState, type GlassActionSweep } from './glass-action-button'
export { GlassTabs, type GlassTabsProps, type GlassTabOption } from './glass-tabs'
export { GlassBadge, type GlassBadgeProps } from './glass-badge'
export { GlassSlideToConfirm, type GlassSlideToConfirmProps, type GlassSlideState, type GlassSlideSize } from './glass-slide-to-confirm'
export { GlassCard, type GlassCardProps } from './glass-card'
export {
  GlassButtonGroup,
  GlassButtonGroupItem,
  GlassButtonGroupSeparator,
  GlassButtonGroupText,
  type GlassButtonGroupProps,
  type GlassButtonGroupItemProps,
  type GlassButtonGroupSize,
  type GlassButtonGroupOrientation,
} from './glass-button-group'
// Building blocks: GlassLens puts the travelling lens on your own tabs (Radix Tabs, a radiogroup).
export { GlassLens, type GlassLensProps } from './glass-lens'
// GlassPopup makes a popup (a select's list, a menu, a popover) one body with the control that opens it: on a neck (`stretch`), over the control (`morph`) or grown out of it (`grow`).
export { GlassPopupAnchor, GlassPopupSurface, GlassPopupText, useGlassPopup, type GlassPopup, type GlassPopupFrom, type GlassPopupOpening } from './glass-popup'
// The page's tempo: `default` (each motion at the time it was made with) or `quick` (Emil Kowalski's timings); a component's `tempo` prop overrides it.
export { setGlassTempo, glassTempo, QUICK, type GlassTempo } from './engine'
// GlassCounter is a number whose digits roll to their new value on drums (the value beside a RangeSlider's label); not glass.
export { GlassCounter, REEL, type GlassCounterProps } from './glass-counter'
export { GlassLayer, GlassStyles, GlassSwap, GlassReveal, GLASS_REVEAL, followGlass, GLASS_CSS, useGlassTempo, type GlassLayerProps, type GlassMaterial, type GlassDroplet, type GlassOptics } from './glass-layer'
```
