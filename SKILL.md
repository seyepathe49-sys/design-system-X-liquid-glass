---
name: "Liquid Glass UI/UX"
description: "Applies the Liquid Glass UI/UX design system (github.com/bilalgursen/liquid-glass, React components drawn in WebGL2 with real refraction, neutral Apple-style glass) faithfully to any React, Next.js or Vite project: installs the real kit files, picks the right component by verb and follows its layout and UX rules; use it when the user asks for Liquid Glass, glass buttons, cards, tabs, sliders, switches, selects, menus, popovers, dialogs, toasts, accordions, search or a whole glass screen."
---

# Liquid Glass UI/UX

A faithful, reusable guide to the **Liquid Glass UI** design system: copy-paste React components drawn by a shared WebGL2 engine, one verb each, with behaviour from UI SDK. This skill installs the kit as the real files, picks the right component for a need and composes screens the way the system prescribes.

- **Source of truth**: https://github.com/bilalgursen/liquid-glass — reference commit `eb79ea775ff7f099145a2731c4468dc756337fbf` (2026-12-16, "Merge pull request #157 from bilalgursen/fixes-150-154"). MIT licence, © 2026 Bilal Abdullah Gürşen.
- **Live docs**: https://liquidglass.onemorethink.dev (every page also as Markdown at `/docs/<page>.md`; everything in one file at `/llms-full.txt`; Turkish at `/tr/docs`).
- If the upstream has moved past the reference commit, re-read the live docs for the component you use; props and constants may have changed. The pinned copies in `references/` describe the reference commit.

## 1. Fidelity rules (read first, they win over any habit)

1. **Follow ONLY what the design system contains.** Use only the components, props, tokens, behaviours and layout rules documented here and in `references/`. Do not invent components, colours, gradients, glows, shadows, borders, radii, textures or decorations. When something you need is not in the system, **stop and ask the user** instead of improvising.
2. **Install, never re-implement.** Use the shadcn command or copy the files byte for byte from the pinned commit (`references/file-manifest.md`). Do not write your own shader, port the engine to another library, "simplify" it, rename identifiers or translate it to CSS.
3. **Do not edit files in `components/liquid-glass/`.** Customise only through documented props, `className` (`bg-*`, `text-*`, sizes, position) and the `--glass-tint` CSS variable. Do not tune shader constants or spring values: they define the look.
4. **Copy how the examples call a component, not what they say.** The code in `references/docs-full.md` is the exact source of each live demo: keep its imports, props and composition. Its headings, labels, sample data and links are placeholders: write the project's own, and never carry a demo's URL into the app.
5. **Check the stack first.** React 19, Tailwind CSS v4 and an `@/` import alias to the source folder (the shadcn default). The files already start with `"use client"` (Next.js: import them from server components as usual).
6. **Keep it generic.** Nothing in this skill belongs to a specific project; do not copy project names, copy text or private context into the kit's examples.
7. **The kit grows.** Never write a component count into docs or copy ("twenty components"); list names instead.

## 2. Neutral palette rule (this skill's brief: white, black, greys — Apple style)

The glass itself is colourless: it bends and frosts what is behind it. Keep every surface, text, border, fill and backdrop **white, black or a grey**.

- Text: `text-neutral-900` / `text-white` / greys (the kit's own text tokens are `#1d1d1f`, `#f5f5f7`, muted `#6e6e75` / `#8d8d95`). Surfaces: `#fbfbfc`/`#08090a` backgrounds, `#ececee`/`#121315` stage, `#fff`/`#0d0e10` surface (tokens in `references/engine-and-tokens.md` §8).
- Clear glass needs something to bend: put it over **flat neutral shapes, lines or text** (no gradients, images or SVG behind it); over one flat colour use `material="tinted"` with a `bg-white` / `bg-neutral-*` / `bg-black` class.
- The kit's defaults contain **one hue — blue `#3291FF`** (the accent of Switch, Checkbox and RangeSlider, the Badge/Slide-to-Confirm fill, and the baked-in focus ring) plus red for destructive states. Remove it only through documented props: `color="#1d1d1f"` (or a grey) on Switch / Checkbox / RangeSlider, `fillClassName="bg-neutral-900 text-white"` on Slide to Confirm, `theme` for light/dark. The blue focus ring is baked into the verbatim files and has no prop: **do not edit the files; tell the user and ask before deciding** (full inventory in `references/engine-and-tokens.md` §9).
- Never use the docs site's `--brand`, `--ring`, `--kind-*` or `--tok-*` colours, and never copy a demo's coloured wallpaper.

## 3. Workflow

1. **Understand the need** and name its verb (table below). One need, one component; they never overlap.
2. **Check the stack** (React 19, Tailwind v4, `@/` alias). If missing, fix that first with the user's approval.
3. **Install** the needed items (or the whole kit) — §5.
4. **Open the component's sheet** in `references/components.md` (props/types, usage, accessibility, use-for / not-for) and its demo in `references/docs-full.md`; copy the *call shape*.
5. **Compose the screen** with the layout rules (§6 and `references/layout.md`): glass for the controls, plain panels for everything else.
6. **Verify** with the checklist (§8). Run the project's build/type-check; open the page and check light and dark, reduced motion, keyboard.

## 4. Pick by the verb

One need, one component. They never overlap.

| Verb | Need | Use | Item |
| --- | --- | --- | --- |
| Press | One glass button, or a router link styled as one | `GlassButton` | `button` |
| Merge | One async action whose result shows on the button (Deploy → Deploying… → Deployed ✓) | `GlassActionButton` | `action-button` |
| Travel | Tabs or a segmented control with a sliding glass lens | `GlassTabs` | `tabs` |
| Flow | A one-word "New" badge with its text flowing through glass | `GlassBadge` | `badge` |
| Drag | A deliberate action a stray tap must not trigger (Slide to send $240 → Sending… → Sent ✓) | `GlassSlideToConfirm` | `slide-to-confirm` |
| Hold | A small card of content over colour, imagery or motion (a weather widget, a now-playing card) | `GlassCard` | `card` |
| Share | Two to five related actions in one body of glass (a toolbar, map controls, a split button) | `GlassButtonGroup` | `button-group` |
| Slide | Picking a value on a range (volume, brightness) | `RangeSlider` | `slider` |
| Flip | An on/off setting that takes effect at once | `Switch` | `switch` |
| Tick | Choosing items in a list or a form | `Checkbox` | `checkbox` |
| Stretch | Picking one option from a list that opens out of its button | `GlassSelect` | `select` |
| Open | A few plain actions out of a button, or out of a button group's three dots | `GlassDropdownMenu` | `dropdown-menu` |
| Unfold | A little more about one control, or a few choices for it, out of the button itself | `GlassPopover` | `popover` |
| Grow | A full menu on any side: checkable options, one choice among a few, groups, shortcuts, submenus | `GlassMenu` | `menu` |
| Find | One field that searches several kinds of things, from sources that answer at different speeds | `GlassSearch` | `search` |
| Type | Short text in a form (a name, an email address, a code), with a clear button and a message when the value fails its check | `GlassInput` | `input` |
| Rise | A task the whole page waits for: a short form, a rename, a question before something is deleted | `GlassDialog` | `dialog` |
| Expand | A short list looked at one item at a time (pills that open into cards), or questions and answers (`variant="tiles"`) | `GlassAccordion` | `accordion` |
| Arrive | News that asks nothing, or offers one way back (saved, sent, Undo), and the outcome of something that took a moment | `GlassToaster` | `toast` |
| Spin | A date or a time that is near and roughly known (send later, a reminder, a booking in the next weeks), on wheels | `GlassDateReel` | `date-reel` |
| Turn | The one step that changes the whole screen (sign in, pay, open the product): the page turns behind a band of colour | `sweepPage` | `sweep` |
| Browse | A short set of peers browsed by drag, flick or buttons, neighbours in view (**held back upstream at this commit**: files and demos exist, not in the published registry/docs) | `GlassCarousel` | `carousel` (copy by hand) |
| Roll | A number whose digits roll on drums (not glass; ships with Tabs and RangeSlider) | `GlassCounter` | (inside `tabs` / `slider`) |
| — | All of them, the controls included | — | `liquid-glass` |

## 5. Install and setup

```bash
# One component (items: button, action-button, tabs, badge, slide-to-confirm, card, button-group, slider, switch, checkbox, select, dropdown-menu, popover, menu, search, input, dialog, accordion, toast, date-reel, sweep)
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/<item>.json
# The whole kit
npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/liquid-glass.json
```

- Keep the CLI version as written (`shadcn@4.24.1`), never `@latest`.
- Files land in `components/liquid-glass/` (under the project's `src/` if it uses one). By hand: copy `src/components/liquid-glass/` from the pinned commit verbatim (see `references/file-manifest.md` for every file, checksum, dependency graph and raw URL), then `npm i @ui-sdk/core@0.1.0-beta.13 @ui-sdk/react@0.1.0-beta.13`.
- Everything except `GlassActionButton`, `GlassBadge`, `GlassSlideToConfirm`, `GlassCard` and `sweepPage` takes its behaviour from UI SDK and needs both `@ui-sdk/*` packages (beta: keep the exact pinned versions and bump them together). No other npm package is required; there is no CSS file to import (components inject their rules).
- The kit's files import each other **relatively**; the project's own code imports them through the alias (`@/components/liquid-glass`).
- The kit ships **no icons**: install a set. The examples use Hugeicons (`@hugeicons/react` + `@hugeicons/core-free-icons`: `<HugeiconsIcon icon={PlayIcon} />`); any inline SVG set works.
- **Vite / Next.js / TanStack Start / React Router**: nothing framework-specific; the glass needs WebGL2 in the browser and degrades to plain CSS without it. Vue, Svelte, Solid, Angular are "coming soon" upstream — React only.
- **Light/dark**: the glass reads the nearest opaque background and the element's own colours, so it follows any theme system (docs use `<html data-theme="dark">`). Controls (Switch, Checkbox, RangeSlider) take `theme="light" | "dark"`.
- **Speed**: two tempos, `default` and `quick` (Emil Kowalski's timings). `setGlassTempo('quick')` for the page or a component's `tempo` prop (the prop wins).
- **Browser support**: current desktop/mobile browsers with WebGL2. With reduced motion springs stand still.

## 6. Complete catalogue, recipes and layout rules (verbatim from the upstream skill)

The sections below are the upstream's own skill text (bilalgursen/liquid-glass, `skills/liquid-glass/SKILL.md` at the reference commit), kept word for word because it is the most precise statement of how the components must be used.

### Import from the component's own file

The index (`@/components/liquid-glass`) exports `GlassButton`, `GlassActionButton`, `GlassTabs`, `GlassBadge`, `GlassSlideToConfirm`, `GlassCard`, `GlassButtonGroup` and the building blocks. Everything else is imported from its own file.

| Component | Import from | Parts and main props |
| --- | --- | --- |
| `GlassButton` | index | `material` (`clear` \| `tinted`), `size`, `icon`, `iconPosition`, `tint`, `asChild` |
| `GlassActionButton` | index | `onAction`, `pendingLabel`, `successLabel`, `resetAfter`, `size`, `sweep` (`true` or `{ change, from, colors }`: its success turns the whole page, as `sweepPage` does) |
| `GlassTabs` | index | `options`, `value`, `onValueChange`, `aria-label`, `size` |
| `GlassSlideToConfirm` | index | `children` (the instruction, a string), `onConfirm`, `pendingLabel`, `successLabel`, `errorLabel`, `fillClassName`, `size` |
| `GlassCard` | index | `blur` (`3px`), `tint` (`0.85` light, `0.62` dark), `live` when something moves behind it, `material` |
| `GlassButtonGroup` | index | `GlassButtonGroupItem`, `GlassButtonGroupSeparator`, `GlassButtonGroupText`; `orientation`, `size`, `material`, `disabled` |
| `RangeSlider` | `controls/RangeSlider` | `value`, `onChange`, `min`, `max`, `step`, `label`, `size` |
| `Switch` | `controls/Switch` | `checked`, `onChange`, `label`, `size` |
| `Checkbox` | `controls/Checkbox` | `checked`, `onChange`, `label`, `size` |
| `GlassSelect` | `glass-select` | `label`, `options`, `value`, `onValueChange`, `placeholder` |
| `GlassDropdownMenu` | `glass-dropdown-menu` | `GlassDropdownMenuTrigger` (`asChild`), `GlassDropdownMenuContent`, `GlassDropdownMenuItem` (`onSelect`, `destructive`), `GlassDropdownMenuSeparator` |
| `GlassPopover` | `glass-popover` | `GlassPopoverTrigger`, `GlassPopoverContent` (`over`, `align`), `GlassPopoverTitle`, `GlassPopoverDescription`, `GlassPopoverClose` (`variant="solid"`, `onClick`) |
| `GlassMenu` | `glass-menu` | `GlassMenuTrigger`, `GlassMenuContent` (`side`, `align`), `GlassMenuItem` (`onSelect`, `destructive`, `shortcut`), `GlassMenuCheckboxItem` (`value`, `checked`, `onCheckedChange`), `GlassMenuRadioGroup` + `GlassMenuRadioItem`, `GlassMenuGroup` + `GlassMenuLabel`, `GlassMenuShortcut`, `GlassMenuSeparator`, `GlassMenuSub` + `GlassMenuSubTrigger` + `GlassMenuSubContent` |
| `GlassSearch` | `glass-search` | `label`, `layers` (`{ value, label, icon, items?, search? }[]`), `onAction(item, layer)`, `placeholder`, `layersAfter` |
| `GlassInput` | `glass-input` | UI SDK's `Field` and `FieldLabel` around it; `size`, `start`, `end`, `clearable`, `clearLabel`, `shake`, `value` / `defaultValue` / `onValueChange`, `controller`, `material`; `GlassInputError` (`match`, `hideAfter`, `onShownChange`) right after it, one per message |
| `GlassDialog` | `glass-dialog` | `GlassDialogTrigger` (a `GlassButton`; `asChild`), `GlassDialogContent` (`dim`, `inline`), `GlassDialogIcon`, `GlassDialogTitle`, `GlassDialogDescription`, `GlassDialogFooter` (`stack`), `GlassDialogClose` (`variant="solid"` or `"destructive"`, `value`, `onClick`, `type="submit"`); `alert`, `createDialogController()`, `createAlertDialogController()`, `createConfirm()` |
| `GlassAccordion` | `glass-accordion` | `GlassAccordionList`, `GlassAccordionItem` (`value`), `GlassAccordionTrigger`, `GlassAccordionContent`, `GlassAccordionPrevious`, `GlassAccordionNext`, `GlassAccordionClose`; `variant`, `defaultValue` / `value` (lists), `multiple`, `collapsible`, `hiddenUntilFound` |
| `GlassToaster` | `glass-toast` | `GlassToaster` once near the root (`side`, `align`, `maxVisible`, `gather`, `title`, `labels`, `expanded`, `toaster`), then `toast()`, `toast.success` / `.info` / `.warning` / `.error` / `.loading`, `toast.promise()`, `toast.update()`, `toast.dismiss()`; `createToaster()`; for a toast of your own: `GlassToast` (`icon`), `GlassToastTitle`, `GlassToastDescription`, `GlassToastAction`, `GlassToastClose` |
| `GlassDateReel` | `glass-date-reel` | `mode` (`datetime`, `date`, `time`), `value` / `defaultValue` / `onValueChange` (ISO strings), `min`, `max`, `minuteStep`, `hourCycle`, `locale`, `unavailable`, `controller`, `name`; a Field's label or `aria-label` names it |
| `sweepPage` | `glass-sweep` | A function: `sweepPage({ ...sweepFrom(control), work, change })` returns `false` when nothing can play (then call `change` yourself); `from` (`top`, `bottom`, `left`, `right`, `center`), `colors` (four hex from the back of the band's wake to its front: deep, vivid, light, pale; or `null`, the kit's palette); `pullPage(slider)` before a Slide to Confirm's sweep; defaults on `SWEEP` |

Every prop, with its default, is in `references/components.md`.

```tsx
import { HugeiconsIcon } from '@hugeicons/react'
import { ArrowRight02Icon } from '@hugeicons/core-free-icons'
import Link from 'next/link'
import { GlassActionButton, GlassButton, GlassTabs } from '@/components/liquid-glass'

// Clear glass bends whatever is behind it; tinted glass takes the background class.
<GlassButton icon={<HugeiconsIcon icon={ArrowRight02Icon} />}>Get started</GlassButton>
<GlassButton material="tinted" className="bg-orange-500 text-white">Continue</GlassButton>

// The glass on your own element (keeps its navigation).
<GlassButton asChild><Link href="/docs">Read the docs</Link></GlassButton>

// The arrow floats apart as a droplet; pressed, it melts in and stays merged.
<GlassActionButton material="tinted" className="bg-neutral-900 text-white"
  pendingLabel="Deploying" successLabel="Deployed" onAction={deploy}>
  Deploy
</GlassActionButton>

<GlassTabs aria-label="Range" value={v} onValueChange={setV}
  options={[{ value: 'day', label: 'Day' }, { value: 'week', label: 'Week' }]} />
```

### Return the real promise

`GlassActionButton` (`onAction`) and `GlassSlideToConfirm` (`onConfirm`) show the work on the glass, so hand them the promise of the work itself, never a timer. A rejection springs the slide's thumb back and shows `errorLabel`. The action button stays merged after a success; `resetAfter` (ms) splits its droplet off again. For the one action that changes the whole screen (Publish, Pay, Sign in), give it `sweep={{ change }}`: the page leans in towards where the band will come from while `onAction` runs and a band of colour crosses the screen on the success, with what `change` did (a navigation, a state update) behind it. One such button in an app, not one per screen.

```tsx
<GlassSlideToConfirm pendingLabel="Sending" successLabel="Sent" onConfirm={send}>Slide to send $240</GlassSlideToConfirm>
```

### The group is the glass, its items are plain

`GlassButtonGroup` draws one body of glass and its items are plain buttons (`GlassButtonGroupItem`): never put a `GlassButton` inside it. It is tinted white by default; colour it with a `bg-*` class on the group, or pass `material="clear"`. Nest groups to set some actions apart. It is a toolbar: give it an `aria-label`; Tab stops in it once and the arrow keys move between its items.

### The button becomes what it opens

A popover, a menu and a select's list are the same glass as the button that opened them, so let the component place them.

- **`GlassPopover`.** Its button is hidden while the popover is out, so always leave a way to close: `GlassPopoverClose`, or the press outside. It opens from its button's edge (`over="center"`: around the button). Add no `sideOffset` unless you mean to place it.
- **`GlassMenu`.** Its button is hidden while the menu is out; it closes on a press outside, a choice or Escape. Say where it lies with `side` and `align` on `GlassMenuContent`; never offset it over the button.
- **`GlassDropdownMenu`.** To open it from a button group, wrap that one `GlassButtonGroup` and the content in it, and put `GlassDropdownMenuTrigger asChild` around one `GlassButtonGroupItem`.
- **`GlassSelect`.** It is clear glass: give it something to bend.

### Let the search own its list

Give `GlassSearch` its `layers`: each has `items` (known up front, ranked as the user types), `search(query, signal)` (a promise whose results join the list when it settles), or both. Do not filter or debounce yourself, and add no results list of your own under it: the field grows into its own. Its layers bud off as droplets only after the empty field has been waited on (`layersAfter`, `2000ms`), so do not expect them on first paint. It is `48px` tall and clear glass: size its width with `className` and give it something to bend. It covers what is below it when it opens: leave it room, or let it cover.

### The dialog's pane never scrolls

Always give `GlassDialogContent` a `GlassDialogTitle`. Long content scrolls in a child with `min-h-0 overflow-y-auto`, never in the pane.

- **A form.** `<form method="dialog">` with `<GlassDialogClose type="submit" variant="solid">`: it closes only when the form is valid.
- **Inside a box.** `inline` on the content, with `modal="trap-focus"`, keeps it inside the nearest positioned box.
- **A question that must be answered.** Pass `alert`: a press outside does not close it, the pane is narrower (`20rem`) and focus starts on the first Close part, so put Cancel first.
- **Asking from code.** `const ask = createConfirm()`, `controller={ask.controller}` on the dialog, `value="confirm"` on the confirming Close part, then `if (await ask()) …`. With more than two answers, `createAlertDialogController()` and read `returnValue` from `await controller.open()`. `createDialogController()` opens a dialog from anywhere.

Content that belongs to one button and should leave the page usable is a `GlassPopover`, not a dialog.

### Write the pane as Apple writes an alert

The pane is laid out as the Alerts page of Apple's Human Interface Guidelines draws an alert, so write what goes in it by the same rules. The layout is the component's: never set padding, corners, gaps or button heights on the pane or its parts.

- **Ask only when it matters.** A dialog is for what cannot be taken back. Something common and undoable (moving a file to the trash), news that asks nothing, or anything as the page loads is not a reason to stop the page: undo it, or say it with a `GlassToaster` toast.
- **The title says what happened**, in two lines at most, never just "Error". A whole sentence ends in its mark (`Empty the trash?`); a fragment takes a capital on each word and no mark (`Rename Board`).
- **The message only when it adds something**: short, whole sentences, never explaining the buttons.
- **Three answers at most**, each a verb or two for what it does, in title case (`Empty Trash`, `Don't Save`, `Copy Link`). Never `Yes` / `No`; `OK` only when the pane only informs. The way out is always `Cancel`, and it is never `solid`.
- **Write the answers in the order of a row: Cancel first, the main action (`solid`) last.** The footer places them: one or two share the row in one width, the main one trailing; three, or two that do not fit side by side, stack with the main action on top and Cancel at the bottom. Never reverse them yourself; `stack` forces a stack.
- **`destructive` is for a destruction the visitor did not choose.** "Don't Save" when they only closed a draft is `destructive` (Apple's red words on the soft button). When they did choose it (Empty Trash, Delete), the answer that confirms it is `solid`, the main action in Apple's blue. Beside a destructive answer there is always a Cancel.
- **An icon** (`GlassDialogIcon`) is your app's mark or a symbol of the subject. A caution sign only where something may be lost unexpectedly.
- **An alert that comes back every time** may offer to stop asking: a `Checkbox` labelled `Don't ask again` above the footer, read once the answer is in.

```tsx
<GlassDialog alert controller={close}>
  <GlassDialogContent>
    <GlassDialogTitle>Save the changes to “Spring launch”?</GlassDialogTitle>
    <GlassDialogDescription>If you don’t, they will be lost.</GlassDialogDescription>
    <GlassDialogFooter>
      <GlassDialogClose>Cancel</GlassDialogClose>
      <GlassDialogClose variant="destructive" value="discard">Don’t Save</GlassDialogClose>
      <GlassDialogClose variant="solid" value="save">Save</GlassDialogClose>
    </GlassDialogFooter>
  </GlassDialogContent>
</GlassDialog>
```

### The motion owns the accordion's size

`GlassAccordion` is pills that each open into a card: the items stand in a `GlassAccordionList`, and `GlassAccordionPrevious`, `GlassAccordionNext` and `GlassAccordionClose` are yours to place. With `variant="tiles"` the items are the accordion's own children, with no list and no buttons. Each `GlassAccordionItem` has a `value`; `defaultValue` and `value` are lists (`['shipping']`). Do not set a size, corners or vertical margins on an item. Its glass is frosted like the dialog's pane: put it over a picture, a coloured section or a page of text, never on a blank page.

### Bring your own markup with the building blocks

- **`GlassLens`** (ships with `GlassTabs`) puts the travelling lens on your own Radix Tabs or radio group.
- **`GlassPopup`** (`useGlassPopup`, `GlassPopupAnchor`, `GlassPopupSurface`; ships with `GlassSelect`) makes your own menu or popover one body with its control. The content must carry `data-open` / `data-ending-style` and stay mounted while it animates out, as UI SDK's popups do. `useGlassPopup({ opening: 'morph' })` is the popover's motion, with the content wrapped in a `data-glass-list` element and laid over its control; `{ opening: 'grow' }` is the menu's, with the content's children wrapped in a `data-glass-list` element.

### No fallbacks of your own

Without WebGL2, or before the first frame, a component shows its plain CSS look. Reduced motion freezes the glass. The glass reads its colours from CSS, so any theme system works, and clear glass picks its text colour from its own tone. Add no fallback, no dark-mode switch and no motion guard around a component.

### Building a whole screen

One control is the easy case. For an editor, a dashboard or a settings page the layout is yours: panels, grid and spacing are plain markup. Read `references/layout.md` before you write one; it has the recipes and the code. The heights and the 8 px between glass buttons below are the kit's and always hold. The gaps are starting points: where the project has a spacing scale, use its tokens.

General layout craft (hierarchy, responsive structure, right-to-left) is not this skill's: follow the project's conventions.

#### Glass on the controls, plain panels

Buttons, a toolbar, tabs, a slider and a menu are glass. A sidebar, an inspector or a timeline is a plain element with its own background and border. `GlassCard` is a small card over colour or motion, never a layout box. One `GlassActionButton` per screen.

#### Give clear glass something to bend

Clear glass over a flat, empty panel reads as a grey pill: there, use `material="tinted"` with a `bg-*` class. A mask that is one gradient (a fade at an edge) is seen too. The glass does not see shadows, `::before`/`::after`, conic gradients, other masks, rotation or CSS filters.

#### One height per row

A row of controls is `40px` or `48px` tall and everything in it takes the `size` that gives that height. Never scale a control or override its height.

| Row | `GlassButton`, `GlassActionButton`, `GlassButtonGroup` | `GlassTabs` | `GlassSlideToConfirm` | `GlassSelect`, `GlassSearch` |
| --- | --- | --- | --- | --- |
| `32px` | `sm` | — (`sm` is `36px`) | — | — |
| `40px` | `md` | `md` | `sm` | — |
| `48px` | `lg` | `lg` | `md` | always (no `size`) |

`Switch` (`22`, `28`, `36px`) and `Checkbox` (`18`, `22`, `28px`) sit centred in the row. `GlassSelect` is `256px` wide unless `className` gives a width.

#### Icons for actions, words for choices

The kit ships no icons: install a set before building a toolbar. The examples use Hugeicons (`@hugeicons/react` with `@hugeicons/core-free-icons`): `<HugeiconsIcon icon={PlayIcon} />`. Any inline SVG set works. Transport and editing actions (play, skip, undo, redo, split, zoom) are icons, each with an `aria-label`; tabs, options and the main call to action stay words. `GlassButton` takes `icon`; an icon alone is `className="w-10 !px-0"` at `md`. Never size the icon yourself.

#### Group with space, on one scale

Without a project scale: `8px` between the controls of a row, `12px` between rows, `16px` of padding in a panel, `12px` between panels, and at least twice the inner gap between two groups. Two glass buttons closer than `6px` melt into one body, so separate buttons stay `8px` or more apart whatever the scale says; actions that belong together go into one `GlassButtonGroup`.

#### Fill the screen

Columns stretch to the bottom and scroll inside themselves (`min-h-0`, `minmax(0, 1fr)`, `overflow-auto`). The top bar is full: the name at one end, the actions at the other, the screen's main control between them.

#### One word in a badge

`GlassBadge` is `22` by `64px` and its text flows through it: one word that fits whole ("New", "Beta", about six letters). A status with more to say is a plain element.

#### Pick what opens by what it holds

A field's value among several → `GlassSelect`. A few plain actions → `GlassDropdownMenu`. Checkbox or radio items, groups, submenus or a set side → `GlassMenu`. More about one control with the page still usable → `GlassPopover`. The whole page waits → `GlassDialog`.

### Before you finish

Look for each of these in what you wrote.

| Before | After | Why |
| --- | --- | --- |
| A shader, a `backdrop-filter` or a canvas of your own "like" the kit's | The installed component | The look depends on the engine's exact constants |
| An edit inside `components/liquid-glass/` | A documented prop, `className` or `--glass-tint` | The files are copied verbatim, never changed |
| `import { GlassSelect } from '@/components/liquid-glass'` | `from '@/components/liquid-glass/glass-select'` | Only the index's own components come from the index |
| `onAction={() => setTimeout(done, 1000)}` | `onAction={() => deploy()}`, returning the promise | The glass shows the real work |
| `<GlassButton>` inside a `GlassButtonGroup` | `<GlassButtonGroupItem>` | The group is the glass; a button in it is glass on glass |
| A `GlassButtonGroup` with no `aria-label` | Name the toolbar | It is one tab stop and needs a name |
| `sideOffset` on a popover, or a menu offset over its button | `over`, `side` and `align` | The button becomes what it opens |
| A `GlassPopover` with no way to close | `GlassPopoverClose` | Its button is hidden while it is out |
| A results list under `GlassSearch`, or `filter` / debounce around it | `layers` with `items` or `search` | The field grows into its own list |
| `overflow-y-auto` on `GlassDialogContent`; no `GlassDialogTitle` | Scroll in a child with `min-h-0`; add the title | The pane never scrolls; a dialog needs a name |
| `variant="destructive"` on Delete after the visitor pressed Delete | `variant="solid"` | Red is for a destruction they did not choose; what they chose is the main action |
| `OK` / `Yes` / `No` as a dialog's answers, or four of them | One or two verbs each (`Empty Trash`, `Cancel`), three at most | The answers say what they do |
| The main action first, or `flex-col-reverse` / `p-*` / `rounded-*` on the pane or footer | Cancel first, the main action last, no layout classes | The footer orders and stacks them as Apple does |
| A dialog before an undoable action ("Move to Trash?") | Do it, with an Undo toast | Ask only before what cannot be taken back |
| `rounded-*`, `my-*` or `h-*` on a `GlassAccordionItem` | Leave them off | The motion owns them |
| `if (!webgl) …` or a `prefers-reduced-motion` branch around a component | Remove it | The component already falls back |
| `<GlassButtonGroupItem>Undo</GlassButtonGroupItem>` | `<GlassButtonGroupItem aria-label="Undo"><HugeiconsIcon icon={Undo02Icon} /></GlassButtonGroupItem>` | Toolbar actions are icons; an icon alone needs a name |
| `size="sm"` beside `size="lg"`, or `h-9` / `scale-90` on a glass control | One `size` for the row | A row has one height, `40px` or `48px` |
| `gap-1` between `GlassButton`s | `gap-2`, or one `GlassButtonGroup` | Under `6px` the buttons melt into one body |
| `<GlassBadge>draft · saved</GlassBadge>` | A plain element | The badge holds one word that fits its `64px` |
| `className="opacity-40"` on a button that cannot be used | `disabled` | A faded button that still answers a press reads as broken |
| `<GlassCard>` around a sidebar, an inspector or the page | A plain panel | Glass is for the controls |
| Clear glass over one flat colour | `material="tinted"` and a `bg-*` class | Clear glass needs something to bend |
| A panel shorter than its column; `1fr` beside a long list | `min-h-0` on the panel, `minmax(0, 1fr)` on the track | A panel that ends with its content leaves a hole under it |
| An empty `flex-1` spacer across the top bar | The screen's main control, or close the bar up | No empty strip |
| `GlassSelect` and a `md` button in one row | The button takes `lg` | A row with a select is a `48px` row |

### Components and exports not covered by the upstream table above

| Component | Import from | Notes |
| --- | --- | --- |
| `GlassCarousel` (+ `GlassCarouselSlides`, `Item`, `Controls`, `Indicators`, `Play`, `Previous`, `Next`) | `glass-carousel` | Held back upstream: copy by hand. Props: `slideSize`, `height`, `orientation`, `interval`, `controller`; Slides `fade`, `bend`. Sheet in `references/components.md` §21 |
| `GlassCounter`, `REEL` | index | Digits roll on drums; not glass; used for RangeSlider's value |
| `GlassLens` | index | Travelling lens for your **own** Radix Tabs / radiogroup markup |
| `GlassPopupAnchor`, `GlassPopupSurface`, `GlassPopupText`, `useGlassPopup` | index | Make your own popup one body with its control (`stretch` / `morph` / `grow`) |
| `GlassLayer`, `GlassStyles`, `GlassSwap`, `GlassReveal`, `followGlass`, `GLASS_CSS`, `useGlassTempo` | index | Glass behind your own host element (`data-glass-host`, layer is the host's first child) |
| `setGlassTempo`, `glassTempo`, `QUICK` | index | Page tempo |
| `GlassInputError` | `glass-input` | Validation message pill |
| `toast()` | `glass-toast` | Imperative toast API (with `GlassToaster` mounted once) |
| `sweepPage`, `sweepFrom`, `pullPage` | `glass-sweep` | Whole-page turn behind a band of colour |
| `gatherPage`, `leanPage` | `glass-gather` | The page leans in towards a point |
| `createAccordionController`, `createCarouselController` | their component files | Open/drive from outside |
| `Icon` | `controls/Icon` | Tiny built-in SVG icons for RangeSlider `startIcon`/`endIcon` |

## 7. UX patterns of the system

- **One verb, one component**: pick by what the interaction *does* (press, merge, travel, flow, drag, hold, share, slide, flip, tick, stretch, open, unfold, grow, find, type, rise, expand, arrive, spin, turn, browse).
- **The glass is the control**: it swells under the pointer, pulls and swings back (`pull`), lights on press (the engine's rule; no component draws a light of its own; no light follows a resting pointer).
- **The button becomes what it opens**: select, menu, popover and dropdown grow out of their trigger as one body (`stretch` neck, `morph`, `grow`); do not offset them.
- **Async honesty**: return the real promise from `onClick` / `onAction` / `onConfirm`; the glass shows the real work (Deploying… → Deployed ✓).
- **Deliberate actions drag**: Slide to Confirm for what a stray tap must not trigger; dialogs only before what cannot be undone (otherwise do it and offer Undo in a toast).
- **Labels**: icons for actions (with `aria-label`), words for choices; one-word badges.
- **Accessibility is built in** (UI SDK): real `<button>`s, roving focus, toolbar with one tab stop, `aria-hidden` canvases, announcements for pending/success. Name toolbars and dialogs.
- **Motion**: hover nudges are `motion-safe:`; reduced motion freezes springs and falls back to opacity.

## 8. Verification checklist (UI/UX)

- [ ] Stack: React 19, Tailwind v4, `@/` alias; both `@ui-sdk/*` at the pinned version; build and type-check pass.
- [ ] `components/liquid-glass/` is byte-identical to the pinned commit (compare git blob ids from `references/file-manifest.md`); no edits.
- [ ] Every glass component used is on the catalogue; none invented; imports from the right file (index only for index exports).
- [ ] Each need uses the component of its verb (no `GlassButton` inside a `GlassButtonGroup`, no hand-rolled select/menu/dialog).
- [ ] Palette is neutral: no hue anywhere (see §2); default blue overridden via documented props, or the focus-ring conflict reported to the user.
- [ ] Clear glass sits over something that bends (neutral shapes/text) or is `tinted` with a `bg-*` class.
- [ ] One height per row (`40` or `48`, `32` only for `sm` rows); no `scale-*`/`h-*` on glass; gaps ≥ 8 px between glass buttons (never < 6 px).
- [ ] Glass only on controls; panels, sidebars, inspectors and pages are plain elements; no empty strips or holes (`min-h-0`, `minmax(0,1fr)`).
- [ ] Icon-only controls have `aria-label`; toolbars/dialogs named; badge text is one short word.
- [ ] No `if (!webgl)` or reduced-motion branches around components; they fall back themselves.
- [ ] Promises returned from handlers; no fake `setTimeout` success.
- [ ] Light and dark checked; keyboard (Tab, arrows, Enter/Space, Escape) works; reduced motion checked.
- [ ] Demo copy, data and URLs replaced with the project's own.

## 9. References (load on demand)

- `references/components.md` — technical sheet of **every** component and building block: file, import, install item, closure files, npm packages, exact exported TypeScript types and signatures (verbatim), upstream docs text (props tables, usage, accessibility, use-for / not-for), list of demos.
- `references/engine-and-tokens.md` — WebGL2 engine, shaders, hooks, state/tempo, fallbacks, DOM contract, optics, size/radius scales, injected CSS (verbatim), CSS variables, colour tokens light/dark, springs, motion, neutral-palette adaptation and hue inventory.
- `references/file-manifest.md` — every kit file with size, git blob id, imports, dependencies and role; registry items and commands; pinned raw URLs; other repo paths.
- `references/docs-full.md` — all docs pages verbatim, with the exact source of every live demo.
- `references/layout.md` — building a whole screen (editor shell, toolbar done well and badly).

Upstream licence: MIT (see https://github.com/bilalgursen/liquid-glass/blob/eb79ea775ff7f099145a2731c4468dc756337fbf/LICENSE).
