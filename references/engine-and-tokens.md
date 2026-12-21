<!-- Derived from bilalgursen/liquid-glass @ eb79ea775ff7f099145a2731c4468dc756337fbf. Code blocks are verbatim from the repo unless a heading says otherwise. -->

# Engine, shaders, hooks, tokens and motion

Source of truth: `https://github.com/bilalgursen/liquid-glass` @ `eb79ea775ff7f099145a2731c4468dc756337fbf`. The rule of the whole kit (engine header): **COPY THE FILES VERBATIM. Do not rewrite or "simplify" the shader: the look comes from the exact constants.** Customise only through documented props, `className` and `--glass-tint`.

## 1. Architecture

- **One engine** (`engine.ts`): a single shared **WebGL2** context draws *every* glass surface on the page and copies each result into the surface's own 2D `<canvas>`, so a page full of glass never hits the browser's WebGL context limit. Zero dependencies, plain TypeScript. Accessed with `getGlassEngine()` (returns `null` when WebGL2 is unavailable).
- **Controls renderer** (`controls/glass/runtime.ts`): Slider, Switch and Checkbox keep a second renderer in the same plain WebGL2 (its FRAGMENT is a statement-for-statement port of an earlier three.js graph; **no `three` import exists in the kit at this commit**, even though the generated AI "rules" text of the docs still mentions `three`). Views supply two Canvas2D layers (`bg` beneath the glass, `fg` above) + one lens in design units. Entry: `getGlassRuntime()`; hook `useGlassCanvas(spec)`.
- **Page picture** (`dom-snapshot.ts`): a WebGL lens cannot read page pixels, so `drawDom(ctx, root, options)` paints a good-enough picture of the DOM subtree (backgrounds with size/position/repeat, gradients, images, rounded borders, text, inline SVG, canvas, img/video with object-fit, backdrop blur, one-gradient masks) into Canvas2D; `drawAround` paints the surroundings for the rim mirror. It **cannot see** shadows, `::before`/`::after`, conic gradients, other masks, rotation or CSS filters.
- **`GlassLayer`** (`glass-layer.tsx`): the canvas glass behind a *host* element. A component renders `<Host data-glass-host>` whose **first child is `<GlassLayer …/>`**, then its content (`GlassSwap` for labels/icons that change). The host keeps a CSS fallback look until the glass draws (`data-glass-ready`), and permanently when WebGL2 is missing.
- **Behaviour** comes from **UI SDK** (`@ui-sdk/core`, `@ui-sdk/react`, pinned exactly `0.1.0-beta.13`, beta: bump both together): keyboard, focus, forms, positioning, ARIA. Components with no UI SDK counterpart (Badge, Card, Action Button, Slide to Confirm) are hand-written and dependency-free. The kit keeps its own pointer/drag handling where the glass depends on it (switch knob, slider lens).
- **Popups** (`glass-popup.tsx`): `GlassPopupAnchor` + `GlassPopupSurface` make a popup one body of glass with its control — `stretch` (neck), `morph` (over the control), `grow` (grown out of it); `useGlassPopup`.
- **Page effects**: `glass-gather.ts` (`gatherPage`/`leanPage`: the page leans/gathers towards a point, own WebGL2 context, used by Toast and sweep) and `glass-sweep.ts` (`sweepPage`: whole-page turn behind a wave/band of colour, via View Transitions; `glass-wave-model.ts` + `glass-wave-renderer.ts`).
- **Cost model**: the render loop runs only while a spring moves, a surface is dirty or a press light changes; at rest it stops completely. Off-screen surfaces are not drawn; unchanged frames are not drawn. A motion that resizes/moves glass must run on the engine's frame (`engine.drive(step)`), never a private `requestAnimationFrame` loop. Glass that travels over a still page takes `slack`.
- **Fallbacks**: no WebGL2 or lost context → every surface falls back to plain CSS (never a blank box; do not add `if (!webgl)` branches). `prefers-reduced-motion` freezes springs at their targets and swaps motion for opacity fades (see CSS). Before the first frame, the component's CSS look shows.
- **No global provider.** There is no app-level context provider. Page-wide state is `setGlassTempo()` (module state, `onGlassTempo` subscription, `useGlassTempo()` hook). Internal React contexts exist only inside the popup family, Button Group (`GroupContext`, `Bar`), Dialog, Accordion, Carousel and Toast. Mount `<GlassToaster />` once for toasts; the Dialog/Accordion/Carousel `controller` props open/drive them from outside.

### DOM contract (data attributes the kit reads/writes)

`data-glass-host` (the element that owns a glass layer), `data-glass-ready` (glass is drawing), `data-glass-fallback` (CSS look hidden once ready), `data-glass-tone` (`light`/`dark`: the tone the glass ended up in; text colours follow it), `data-glass-tempo`, `data-glass-drop` (the droplet child), `data-glass-item` / `data-glass-pick` (choices lit when pressed), `data-glass-anchor`, `data-glass-popup`, `data-glass-list`, `data-glass-skip`, `data-glass-off`, `data-glass-gather`, plus per-component ones (accordion, carousel, toast, slide, marquee, letter, spin, draw, in, label, char, hold, moving, traveling, morphing, arriving, highlight, fill, card-shadow).

## 2. Engine header (verbatim)

```ts
// Liquid Glass engine — one shared WebGL2 context that draws every glass surface on the
// page and copies each result into the surface's own 2D <canvas>, so a page full of
// glass never hits the browser's WebGL context limit.
//
// Zero dependencies. A GLSL lens with tinted glass, a 1 px border, a frosted resting
// state, an opt-in gooey droplet and an opt-in frosted blur (cards). The rim mirrors what
// surrounds the glass: a colourful neighbour shows on the side that faces it.
//
// Cost model: the loop runs only while a spring moves, a surface is dirty or the
// cursor light changes; at rest it stops completely. Off-screen surfaces are not
// drawn, and neither is a frame that would come out exactly as the one on the canvas:
// nothing is asked of the GPU for it, and a frame that is drawn sends only what changed.
// `prefers-reduced-motion` freezes every spring at its target.
// If WebGL2 is missing or the context is lost, every surface falls back to plain CSS.
//
// COPY THIS FILE VERBATIM. Do not rewrite or "simplify" the shader: the look comes
// from the exact constants below. MIT — https://github.com/bilalgursen/liquid-glass
```

## 3. Engine API — types, constants, springs (verbatim from `engine.ts`)

These constants *define the look*; do not tune them casually.

```ts
export type Rgb = [number, number, number]

export type Rgba = [number, number, number, number]

/** One frame of one glass shape. Lengths in CSS px; origin = the canvas's top-left. */
export type GlassLens = {
  /** Canvas position inside its positioned parent, and its size. */
  left: number
  top: number
  width: number
  height: number
  /**
   * Room in the canvas that is there for the glass alone, not for its shadow: this much at each
   * side and at the top (CSS px). The drop shadow fades out before the canvas's edge, so a canvas
   * that takes more room in one frame (a pull begins: the glass may stretch) would cast more of
   * it in that frame. With the room named, the shadow ends where it did without it.
   */
  room?: { x: number; top: number }
  /** CSS px per design unit (the shading is designed for a 120-unit-tall lens). */
  unit: number
  /** Body centre and half size. */
  cx: number
  cy: number
  hx: number
  hy: number
  radius: number
  /** The radius of each corner where they differ: top left, top right, bottom right, bottom left (CSS px). Omit it and all four are `radius`. */
  corners?: [number, number, number, number]
  /** Horizontal shift of the body (it pulls back while a droplet separates). */
  bodyX: number
  /** Separated droplet: centre x relative to the lens centre, radius, gooey bridge softness. */
  droplet?: { x: number; r: number; k: number }
  /**
   * More droplets, four at most, each melted into the shape before it (the body, then the
   * droplets listed earlier), so a row of them buds off as one chain (see BUD): centre relative
   * to the lens centre, radius and gooey bridge softness, in CSS px.
   */
  droplets?: { x: number; y: number; r: number; k: number }[]
  /**
   * A second rounded box melted into the body, in any direction: centre relative to the body's
   * centre, half size, corner radius and gooey bridge softness (all CSS px). Omit it and the
   * shape is exactly the body (and droplet) alone.
   */
  blob?: {
    x: number
    y: number
    hx: number
    hy: number
    r: number
    k: number
    /** Gathers the bridge around one point: the softness falls off from `x` (relative to the body's centre) over `w` px, so a thinning bridge narrows into a neck there. */
    neck?: { x: number; w: number }
    /** Fades the softness out towards the body's far edge: `amount` 0–1 (0 = none), recovering over `reach` × the body's height from that edge. */
    fade?: { amount: number; reach: number }
    /**
     * The blob's own glass, when it is not the body's: tint cover (0–1), frost in CSS px, the
     * bend's falloff and depth (as `tune.bendCurve` / `tune.bendDepth`) and a rim line
     * (opacity, width in CSS px). It casts no shadow then, and the two glasses melt at the neck.
     * `color` is its tint colour (left out: the body's `color`), `saturation` how vivid what
     * shows through it is (left out: the lens's own) and `borderShade` the line's grey, from
     * 0 black to 1 white (left out: white).
     */
    material?: { frost: number; blur: number; bendCurve: number; bendDepth: number; borderAlpha: number; borderWidth: number; color?: Rgb; saturation?: number; borderShade?: number }
  }
  /** Bevel width (design units). */
  bevel: number
  /**
   * Width of the band that bends the backdrop (design units), when it must not follow
   * the bevel: a lens with square corners keeps its bevel within the corner radius but
   * still bends as deep as a pill. Omit for the default, `bevel × 0.35`.
   */
  band?: number
  shadow: number
  shadowSoftness: number
  shadowOffset: number
  /** `true`: the drop shadow begins right at the glass's edge. Left out, it comes up a little way off the edge, as the kit's buttons cast it. */
  shadowFlush?: boolean
  /** 0 = flat liquid (no light or shadow), 1 = full glass lighting. */
  strength: number
  color: Rgb
  surface: Rgb
  /** How much the rim thins towards the surface colour (tinted glass). */
  edgeClear: number
  border?: Rgb
  /** Opacity of the border line (0–1, default 1). */
  borderAlpha?: number
  /** Width of the border line in CSS px (default 1). */
  borderWidth?: number
  /** An outline: a second flat line on the very edge of the glass, `width` CSS px wide. The border line, if any, then lies just inside it. */
  outline?: { color: Rgb; alpha: number; width: number }
  /** Textured lens: paints what lies beneath and bends it. */
  refraction?: {
    /**
     * Return `false` when both layers came out exactly as the last time, colours included: they
     * are not uploaded again, not even on a frame that re-read sizes and colours.
     * A painter that declares only `back` has no front layer (none is cleared or uploaded).
     */
    paint: (back: CanvasRenderingContext2D, front: CanvasRenderingContext2D) => void | boolean
    refract: number
    magnify: number
    dispersion: number
    blurCenter: number
    blurEdge: number
    /** 1 = frosted (flat `color`), 0 = perfectly clear. */
    frost: number
    /** Frosted blur of the backdrop: a gaussian deviation in CSS px, like CSS `blur()`. 0 or omitted = sharp. */
    blur?: number
    /** How much of the frost shows over the sharp bend (0–1, default 1). */
    blurMix?: number
    /**
     * Radial bend, as the old SVG card drew it: each point near the rim looks towards the
     * centre, by this fraction of the viewport (0.065 there), falling off as (1 − d/half)^bendCurve,
     * and the frost blurs the bent picture. `refract`, `magnify` and the bend band are then unused.
     */
    radial?: number
    /**
     * Bezel bend, as Glisse's glass bends a picture (github.com/0kzh/glisse, MIT): a point a share
     * x of the bevel's width in from the edge shows what lies `bend × (1 − √((2 − x) x))` further
     * in, along the way in from the rim. `depth` is the bevel's width and `bend` the pull at the
     * very edge, both in CSS px (a bevel as wide as half the glass is a dome: a lens; a negative
     * bend pulls outwards). `zoom` magnifies about the centre (1 = not at all). `split` is how far
     * apart the colours are read along the bend, as a share of it (Glisse: 0.2 × its dispersion).
     * `shine` is the light on the rim, 0–1: a white line 1.2px wide, lit from the upper left and,
     * as its echo, the lower right. `refract`, `magnify`, `radial` and the bend band are then unused.
     */
    bezel?: { depth: number; bend: number; zoom?: number; split?: number; shine?: number }
    /**
     * Glass that travels over a page changing under it (a slide's thumb over its track): the
     * painter paints all of it on every frame, and the glass reads only what lies under its body,
     * bent `refract` at most, and as far again as its blur gathers. Only that part of the
     * picture is uploaded; the rest of the texture keeps what it last held, which the glass never
     * reads (and once it would, the whole picture is painted again). Glass whose reading that does
     * not bound (a bezel, a radial bend, a frost, a blob or droplets, glass melted into another)
     * uploads its whole picture as before.
     */
    part?: boolean
  }
  /**
   * What the rim mirrors, while the glass is clear: the page around it (see MIRROR). `paint` draws it into a context
   * whose origin is the canvas's top-left (one unit = one CSS px), `reach` CSS px past the canvas
   * on every side; leave the glass itself out. `height` is the glass's own height at rest, in CSS
   * px: the rim looks about that far. A neighbour brighter or more colourful than the surface
   * shows on the rim that faces it, and the rim light's far side takes its colour. Without it the
   * glass mirrors the surface colour alone, which shows nothing. The picture is small and taken
   * rarely: when sizes and colours are re-read and when the canvas changes size, a few times a
   * second at most. `live` takes it again while the glass moves, too. A picture that shows
   * something new does not replace the last one at once: the rim goes over to it (MIRROR.fade).
   */
  reflection?: { paint: (around: CanvasRenderingContext2D, reach: number) => void; height: number; live?: boolean }
  /** Fine-tuning of the look. Every field defaults to the kit's own value, noted in brackets. */
  tune?: {
    /** × rim light [1] and × its line's thickness [1]. */
    rim?: number
    rimWidth?: number
    /** × fresnel glow on the lit side [1], × inner shading [1], × top reflection [1], × warm caustic [1]. */
    fresnel?: number
    inner?: number
    reflection?: number
    caustic?: number
    /** × what the rim of clear glass mirrors of its surroundings [1] (see `reflection` above; 0 = nothing). */
    mirror?: number
    /** Falloff of the bend from the rim inwards, an exponent [1.6]; × how far in it reaches [1]. */
    bendCurve?: number
    bendDepth?: number
    /** Saturation of what shows through [1]; × the frost at the rim [1]. */
    saturation?: number
    frostEdge?: number
  }
  /** Rim light leans towards the cursor. */
  cursorLight: boolean
  /**
   * Light let into the glass at one point (a press): centre relative to the body's centre and
   * reach, in CSS px, and how strong (0 = none; see GLOW). It brightens all the glass near it alike, a melted blob
   * included, unless `blob` says how much of it the blob takes (0–1; 0 keeps the light to the body). `halo` lets it
   * spill past one edge, the body's or the blob's (0–1, how much): there
   * it brightens the page's colour the same way. Without it nothing shows outside the glass.
   */
  glow?: { x: number; y: number; r: number; amount: number; blob?: number; halo?: { around: 'body' | 'blob'; amount: number } }
  /** `false`: this glass does not take the light under the pointer (see LIGHT). Every other glass does, unless that light is turned off. */
  pointerLight?: boolean
  /**
   * Another view this glass continues (one shape drawn by two canvases, each on its side of a
   * seam): it takes that view's light of a press (LIGHT) as it is, where it is on screen, instead
   * of one of its own, so the light does not stop at the seam.
   */
  lightOf?: GlassView
  /** Lens centre on screen, for aiming the cursor light. */
  screenX: number
  screenY: number
  /**
   * How large one CSS px of the canvas is on screen: the host's own CSS `scale` and its
   * ancestors' (1 when omitted). Glass that melts into its neighbours (COHESION) is measured with it.
   */
  scale?: number
}

export type GlassView = {
  canvas: HTMLCanvasElement
  ctx: CanvasRenderingContext2D
  dirty: boolean
  /**
   * Set it (and wake the engine) when what lies behind the glass may have changed and the glass
   * itself has not, as on scroll: the layers are painted again, sizes and colours are not re-read.
   */
  repaint?: boolean
  /**
   * What surrounds the glass, when it changes and neither the glass nor what lies behind it
   * does, as a box that scrolls beside it. `'moving'` while it changes: the picture the rim
   * mirrors (see `reflection`) is not taken until it rests, whoever asks for it. `'changed'` (and
   * wake the engine) once it has come to rest: that picture is taken again, and nothing else is
   * read. The glasses told so on one frame go over to their new pictures together, a frame apart.
   * The engine sets both itself for a box that scrolls beside glass that mirrors (AROUND_REST);
   * whoever changes the surroundings some other way sets `'changed'`.
   */
  around?: 'moving' | 'changed'
  visible: boolean
  /** Advance springs; return true while anything still moves. */
  step: (dt: number, reducedMotion: boolean) => boolean
  /** The shape to draw, or null to clear. `refresh`: re-read sizes and colours. */
  lens: (refresh: boolean) => GlassLens | null
  /** The first frame reached the canvas. */
  drawn?: () => void
  /** The GPU context is gone: return to the plain CSS look. */
  lost: () => void
  /**
   * `true`: a pointer that holds this glass pulls it after itself (see PULL). Buttons ask for it;
   * no other glass is pulled. A view may change it at any time: set back to `false`, held glass is let go.
   */
  pull?: boolean
  /** Set by the engine: a pointer holds this glass and may be pulling it. The press lasts as long, outside the glass too. */
  held?: boolean
  /**
   * The CSS scale this view wants on its host (1 = none), when it swells its host itself. The
   * engine writes the host's `scale`: this, times the stretch of a pull. A view that sets it
   * never writes `host.style.scale` itself.
   */
  grow?: number
  /**
   * `true`: this glass is a button (see "The light of a press", above GLOW). A press on it lets
   * light in where it lands (GLOW), on top of the light every glass takes under a press (LIGHT).
   * Left out, the glass is a surface (a card, a menu, a lens) and takes LIGHT alone. The engine
   * hears the press and the keys itself: a view only says what it is.
   */
  button?: boolean
  /** With `button`: the element a press must land in, when it is not the glass's host. */
  pressArea?: Element
  /**
   * `false`: this surface does not take the engine's light around a choice pressed in it (see the
   * rule above GLOW), because it brings that light itself (GlassPopup's lists do) or wants none.
   */
  choices?: boolean
  /**
   * Set by the engine: where a pull has this glass (px from its rest) and how it stretches its
   * host (1 = not at all), as written on the host this frame. A view reads it to undo the stretch
   * on its canvas and draw it in the glass instead (GlassLayer and GlassPopup do).
   */
  pulled?: { x: number; y: number; sx: number; sy: number }
  /**
   * Set by the engine: the hosts of the glass this one melts into (COHESION), or none. Melted,
   * they are one body with it, so a view leaves them out of its picture of what lies behind
   * (GlassLayer does). The list is replaced only when the glass it names changes.
   */
  near?: Element[]
}

export type GlassEngine = {
  add: (view: GlassView) => void
  remove: (view: GlassView) => void
  /** Schedule a frame (call after changing state the springs read). */
  wake: () => void
  /**
   * Hands the engine a motion that resizes or moves glass from outside it (a spring on a host's
   * height, written to the DOM). `step` is called at the start of every frame, before any glass
   * is measured or drawn, with the seconds since the last one, and says whether it still moves:
   * the glass is then drawn as its host is on that same frame. A loop of its own beside the
   * engine's runs after the glass has drawn, and the glass shows the frame before. A motion
   * that rests is let go of; the function returned lets go of it sooner.
   */
  drive: (step: (dt: number) => boolean) => () => void
  /**
   * Lights a glass at its centre with no press behind it, for one that answers what has ended by
   * itself (see the rule above GLOW). A button takes the light of a press (GLOW: it comes up,
   * holds a moment and fades as it spreads): GlassLayer calls it with the swell of a `pulse`. A
   * surface takes the soft light of a choice made in it (GLOW's `select` values). `on`: the
   * element the light is measured on when it is not the canvas's parent (a thumb in its track);
   * `press: true` gives a surface the button's light, spilling past its edge as an open
   * surface's does (a thumb that has ended a slide: white glass shows a light only around itself).
   * `brief: true` times it by GLOW_BRIEF: it peaks at once and fades fast.
   */
  light: (view: GlassView, how?: { on?: HTMLElement; press?: boolean; brief?: boolean }) => void
  /**
   * Whether a light is still on this glass (a press's, or one `light` gave it). Glass that is only
   * drawn while it moves (a lens that has landed) stays until this is false: taken away sooner,
   * what is left of the light would go out in one frame.
   */
  lit: (view: GlassView) => boolean
  /** Any CSS colour (oklch, var(), color-mix…) → 0..1 RGBA. */
  resolveColor: (css: string) => Rgba
}

/** Damped spring. `omega` = speed (rad/s), `zeta` = damping ratio (< 1 bounces). Returns true while moving. */
export type Spring = { x: number; v: number }

export function stepSpring(s: Spring, target: number, { omega, zeta }: { omega: number; zeta: number }, dt: number)

/**
 * The light of a press. The rule, kept here and applied by the engine:
 *
 * - A button is lit by GLOW: a press lets light in where it lands, the light holds a moment and
 *   fades as it spreads. A view says `button: true` and the engine does the rest (Button, Action
 *   Button and Button Group, through GlassLayer). The control of a surface that opens (GlassPopup)
 *   is a button too and brings the same light itself (`glow` on its lens), because there it goes
 *   on to open the surface.
 * - A surface is lit by LIGHT alone: a soft white light where the press lands, for as long as it
 *   is held. Every glass that is not a button is a surface: a card, a menu or a list that has
 *   opened, a lens, a thumb, a badge. Nothing asks for it; `pointerLight: false` on a lens opts out.
 * - A surface that holds choices also lights up around a choice pressed in it, with GLOW's
 *   `select` values: a wide, soft light that stays inside the glass. A choice is an option, a
 *   menu item, or anything marked `data-glass-item` or `data-glass-pick`. The engine does it for
 *   every surface (a menu, a submenu, a card with rows); the lists of a Select, a Dropdown Menu
 *   and a Popover bring the same light themselves (theirs leaves with the surface) and say
 *   `choices: false`.
 * - A button takes LIGHT too, beneath its GLOW. No light follows the pointer, and a pointer that
 *   only rests on the glass lights nothing.
 * - A button that swells by itself at the end of something (GlassLayer's `pulse`: an action that
 *   has succeeded) takes the same GLOW at its centre, as if pressed there once: the swell is a
 *   press nobody made, and it is lit as one. So is the thumb of a slide that has ended in a
 *   success. A surface that lands by itself (a lens arriving on an option, an accordion's item
 *   that opens) takes the soft light of a choice at its centre. The engine does all of it
 *   (`light`); a component says when it has landed, and never draws the light.
 *
 * A new component follows the rule by saying what it is: it never draws a light of its own.
 *
 * GLOW: a press lets light into the glass where it lands. The light paints nothing: it brightens what
 * is already there, keeping its colour (luminance L becomes L^(1 / (1 + amount)) at the centre,
 * so black stays black and white stays white). These are
 * the values for wider controls; GLOW_SMALL, below, holds the same set for small ones.
 */
export const GLOW = {
  /** One press, at the centre of the light. Presses that land before the last has faded add up, to `stack` presses at most. */
  amount: 3.55,
  stack: 3,
  /**
   * A choice made inside an open surface: this much of a press, and a light of its own size. It
   * is a wide, soft light around the choice (`selectReach` at first, `selectSpread` more as it
   * fades, both × the control's height) and it leaves as the surface starts back in.
   */
  select: 0.45,
  selectReach: 1.6,
  selectSpread: 1.2,
  /** A choice's light is gone once the surface is this far back in (0–1 of the way open; higher = it leaves sooner). */
  selectLeave: 0.5,
  /** The light's reach at first, and how much further it spreads as it fades (both × the control's height). */
  reach: 1.65,
  spread: 3,
  /** It stays for at least this long (seconds), comes up at `riseSpeed`, fades at `fadeSpeed` and spreads at `spreadSpeed` (springs: higher = faster). */
  hold: 0.2,
  riseSpeed: 60,
  fadeSpeed: 5.5,
  spreadSpeed: 5,
  /**
   * The press that opens a surface: its light grows with the surface until it covers it whole
   * (its reach ends at `cover` × the surface's diagonal). It lets go once the surface is this
   * far open (0–1) and fades at `coverFadeSpeed`: a flash, not a wash.
   */
  cover: 0.9,
  coverUntil: 0.1,
  coverFadeSpeed: 10,
  /** How much of the light spills past an open surface's edge (0 = none). */
  halo: 0.35,
}

/**
 * What the rim mirrors of the page around the glass. Each point of the rim looks outwards and
 * takes the colour of what it faces, where that differs from the surface the glass sits on: an
 * orange button above a control shows as an orange edge along its top. Only clear glass
 * mirrors: glass in its own colour (tinted, or a lens frosted over at rest) shows nothing.
 * These values are the look.
 */
export const MIRROR = {
  /**
   * How much of a neighbour shows on the rim's line (1 at most: the line is the rim light's own,
   * as thin as the one that leans towards the cursor), and in the band that begins inside it.
   */
  line: 1,
  band: 0.7,
  /**
   * How deep that band goes: this × the glass's shorter half (or its reach, on taller glass).
   * The rim's edge looks `reach` far; the look shortens with depth and ends here, so a
   * neighbour's picture fills the band where it is near and thins out where the rim turns
   * away from it: a crescent on a round glass.
   */
  depth: 0.58,
  /** How fast the picture fades from the rim inwards, an exponent (1 = evenly, higher = it keeps closer to the rim). */
  fall: 1,
  /** How soft the picture is: the patch each point gathers, × the reach (0 = a sharp mirror). */
  soft: 1,
  /** How much more than its plain difference from the surface a neighbour counts. */
  gain: 1.8,
  /** How much a darker neighbour dims the rim (× the above; 0 = not at all). */
  dim: 0.65,
  /**
   * Glass that lies on a picture (a photo, a coloured block) mirrors what differs from that
   * picture, not from the page: what is under it shows through and is no neighbour, so the tint
   * covers the glass to its edge. The picture counts from this much difference from the page's
   * surface (0–1; below it, it is a neighbour's colour reaching in), and in full from `underFull`.
   */
  under: 0.08,
  underFull: 0.24,
  /** How far the rim's edge looks: this × the glass's height, between `reachMin` and `reachMax` px. */
  reach: 0.55,
  reachMin: 24,
  reachMax: 96,
  /** What a point gathers along its look: shares from its near part, from further out and from its far end. */
  near: 0.25,
  mid: 0.35,
  far: 0.4,
  /** The rim light's far side: its brightness (× the lit side's), and how much of the surroundings' colour it takes (0 = always white). */
  bounce: 0.6,
  tint: 1,
  /**
   * A new picture of the surroundings does not take the old one's place at once: the rim goes
   * over to it in this long (ms), slowly out of the old colours and slowly into the new ones, as
   * a breath (0 = at once). The two pictures are mixed into the one the glass reads, a few
   * thousand texels: the glass itself reads no more than before. A picture that shows what the
   * last one showed starts nothing.
   */
  fade: 600,
}

/**
 * The same light on a small control: a single icon, or a label of about five letters (up to
 * roughly twice as wide as it is tall, as in GOOEY). In between the two sets are blended. The
 * light stays close to the press there, comes up slower and holds until the surface is half open.
 */
export const GLOW_SMALL: typeof GLOW = { ...GLOW, reach: 0.7, spread: 0.7, riseSpeed: 24, coverUntil: 0.5 }

/**
 * The light of a glass lit once by itself and briefly (`light(view, { brief: true })`): the Tabs
 * lens as it lands, a Slide to Confirm thumb that has ended in success. It peaks at once, holds
 * barely and fades fast; these replace GLOW's timing for that one light, whatever the glass's size.
 */
export const GLOW_BRIEF = { hold: 0.05, riseSpeed: 90, fadeSpeed: 11, spreadSpeed: 10 }

/** The light on a morphing control (Popover): GLOW's, staying longer and adding up a little further. */
export const MORPH_GLOW: typeof GLOW = { ...GLOW, stack: 3.5, hold: 0.5 }

export const MORPH_GLOW_SMALL: typeof GLOW = { ...GLOW_SMALL, stack: MORPH_GLOW.stack, hold: MORPH_GLOW.hold }

/**
 * LIGHT, the light every glass takes under a press and the only one a surface takes (the rule is
 * above GLOW): glass lit from within, beginning where the press landed. A press (any
 * pointer, or Space / Enter on the focused control) brings it up, and it stays at that point of
 * the glass for as long as the press is held, wherever the pointer goes; let go, it sinks back.
 * It follows nothing, and a pointer that only rests on the glass lights nothing. It is white laid over the
 * glass: strongest at that point, falling off evenly to nothing at its radius, and it never
 * leaves the glass. Every glass takes it: the kit's controls, and a surface that opens
 * (GlassPopup), on top of its own light (GLOW). A lens that says `pointerLight: false` does not,
 * and `on: false` turns it off everywhere. The light and its numbers are those of Glass HQ's liquid-glass 0.0.2 (MIT,
 * https://github.com/Glass-HQ/liquid-glass). Read on every frame: do not tune them casually.
 */
export const LIGHT = {
  on: true,
  /** How white the glass is under the pointer at full light (0–1): on a light page, and on a dark one. */
  strength: 0.3,
  strengthDark: 0.16,
  /** How much of the full light a press brings. */
  press: 1,
  /** The light's radius: `size ×` the glass's longer side, between `sizeMin` and `sizeMax` px. */
  size: 0.9,
  sizeMin: 36,
  sizeMax: 180,
  /** A press comes up in about `rise` seconds, overshooting a little (`riseBounce`: 0 = none), and sinks back in `fade` seconds, without bounce. */
  rise: 0.24,
  riseBounce: 0.2,
  fade: 0.42,
}

/** Every spring the kit uses. Hover width/height bounce out of phase: the glass wobbles like a drop. */
export const SPRINGS = {
  press: { omega: 16, zeta: 0.6 },
  hoverX: { omega: 17, zeta: 0.42 },
  hoverY: { omega: 12, zeta: 0.34 },
  /** A droplet separating from the body: slow, one small overshoot. */
  dropletOut: { omega: 5, zeta: 0.72 },
  /** The droplet melting back in (pointer leaves or presses). */
  dropletIn: { omega: 13, zeta: 0.7 },
  /** A row of droplets budding off (BUD): the body pulling back, a droplet on its way out, and all of it going back in. */
  budBody: { omega: 9, zeta: 0.6 },
  budOut: { omega: 10.8, zeta: 0.75 },
  budIn: { omega: 31.46, zeta: 1 },
  /** A lens sliding to the newly selected option. */
  slide: { omega: 14, zeta: 0.75 },
  /** A dragged lens following the finger. */
  drag: { omega: 40, zeta: 0.999 },
} as const

/**
 * Glass that a held pointer pulls after itself: press it, drag away, and it follows a little way
 * through a rubber band, stretches along the pull and thins across it, then swings back like gel
 * when let go. It is for buttons: the engine does it for glass whose view says `pull: true`
 * (GlassLayer does, so Button, Action Button and Button Group; `pull={false}` there keeps one in
 * its place), the innermost one under the press, by moving and stretching its host (CSS
 * `translate` and `scale`, content included). The control of a surface that opens (GlassPopup:
 * Select, Dropdown Menu, Popover, Menu) is a button too while it is shut, and opens when the press
 * is let go on it. No other glass is pulled, and `on: false` here turns it off everywhere. The motion and its numbers are those of Glass HQ's liquid-glass 0.0.2 (MIT,
 * https://github.com/Glass-HQ/liquid-glass). Read on every frame: do not tune them casually.
 */
export const PULL = {
  on: true,
  /**
   * Glass whose longer side is at most this (px) is small: it follows the pointer from the point
   * it was pressed at. Larger glass moves only once the pointer is past its edge, by how far past.
   */
  smallUntil: 72,
  /** The furthest the pull moves small glass, px: `smallReach + smallReachPerPx × its longer side`. */
  smallReach: 4,
  smallReachPerPx: 0.15,
  /** The same for larger glass, `reachMax` at most. */
  reach: 3,
  reachPerPx: 0.04,
  reachMax: 10,
  /** How fast the band stiffens: 0.55 is a scroll view's. */
  resistance: 0.55,
  /** Following the pointer takes `follow + followPerPx × the longer side` seconds, without bounce (larger glass is heavier). */
  follow: 0.18,
  followPerPx: 5e-4,
  /** Let go: back to rest in about `release` seconds, overshooting like gel (`releaseBounce`: 0 = none, towards 1 = more). */
  release: 0.5,
  releaseBounce: 0.42,
  /**
   * The stretch along one axis: `stretch × the pull ÷ the glass's size that way`, plus
   * `stretchPerSpeed ×` the pull's own speed and `stretchPerDrift ×` the speed the glass's place
   * on the page moves at (px/s). Small glass stretches by `smallStretchMax` at most, larger by
   * `stretchMax`. Across, the glass thins by the square root of the stretch.
   */
  stretch: 0.5,
  stretchPerSpeed: 7e-5,
  stretchPerDrift: 5e-5,
  smallStretchMax: 0.2,
  stretchMax: 0.12,
  /** The drift speed is smoothed in at this rate while held, and dies out at `driftOut` (per second). */
  driftIn: 12,
  driftOut: 10,
}

/**
 * Cohesion: the glass of two buttons that come near each other melts into one body, as two drops
 * of liquid do. Within reach the sides that face each other lean out, nearer still a bridge forms
 * between them, and it thins and lets go as they part, whatever brings them together: a pull, a
 * swell, the layout. It is for buttons: the engine does it for glass whose view says
 * `button: true` (GlassLayer's, so Button, Action Button and Button Group). A surface (a card, a
 * menu, a lens) never melts, and a button never melts into glass it sits inside. Each canvas
 * draws its own side of the bridge, up to the line where the two glasses are as near, and across
 * the bridge they share their looks (bevel, bend, tint, shadow), so the line does not show (one
 * over the other, each casts its own shadow whole instead: the upper one's falls across the line). Joined,
 * the light of a press on one runs on into the other (`light` says how much of it), as far as it
 * reaches (GLOW and LIGHT, measured from where the press landed). The shape is a smooth union of
 * the glasses' distance fields, the fusion of Liquid Glass Studio (MIT,
 * https://github.com/iyinchao/liquid-glass-studio). `on: false` turns it off everywhere. Read on
 * every frame: do not tune them casually.
 */
export const COHESION = {
  on: true,
  /**
   * How soft the bridge is: `reach ×` the shorter glass's height, between `reachMin` and
   * `reachMax` px. Two glasses begin to melt once the gap between them is under this (it eases in
   * until the gap is half of it), and join into one once the gap is under half of it.
   */
  reach: 1.2,
  reachMin: 2,
  reachMax: 6,
  /**
   * How much of the light of a press on one glass runs on into a glass it has melted into, once
   * the bridge between them has some body (0 = none: each keeps its own light; 1 = all of it, as
   * one body). Short of that, the light crosses only where the two meet.
   */
  light: 0.07,
  /** That light fades as it goes into the other glass, as a reflection would: it is down to a third this far from where the two meet (× that glass's half height). */
  lightFade: 1,
}

/** The bridge's softness between glass of this height (px) and glass as tall or taller (COHESION); 0 while it is off. */
export function cohesionSoftness(height: number)

/**
 * Budding: a row of droplets let out of a body's end as one chain (GlassLayer with more than one
 * `data-glass-drop`; GlassSearch's layers). The body pulls back, and its end leaves the first
 * droplet behind where that one belongs: it swells there and pinches off. The others come out
 * of the first one's far side as one small string, and grow as they spread to their places,
 * letting go of each other on the way. Going back in is one quick motion (SPRINGS.budIn). Each
 * droplet's own element rides with it (GlassLayer writes where it is and how far out). These
 * values are the look: do not tune them casually.
 */
export const BUD = {
  /**
   * The body has pulled back for this long (seconds) before the first droplet shows. The others
   * follow it together, `lead` later, each of them `stagger` after the one before: the first is
   * out and free of the body while the rest are still a small cluster at its end.
   */
  wait: 0.117,
  lead: 0.05,
  stagger: 0.02,
  /** Where the others start from: this share of the way from the first droplet's place to their own (0 = all out of the first, 1 = each in its place). */
  from: 0.5,
  /** A droplet's size as it comes out (× its own). It is full size this far along its way (0–1), each one after the first that much later. */
  seed: 0.35,
  grown: 0.55,
  grownStep: 0.05,
  /** The furthest a droplet swings past its place (× its way there). The canvas keeps room for it. */
  overshoot: 0.06,
  /** The bridge between a droplet and what it buds from: its softness at most, × the glass's height at rest. */
  softness: 0.26,
}

/**
 * Presses the kit sends itself: GlassPopup keeps a press that would open its surface and hands it
 * on when it is let go. Such a press is no pointer holding the glass: nothing is pulled or lit by
 * it, and no release follows it. Whoever dispatches one adds it here first.
 */
export const HANDED_ON = new WeakSet<Event>()

/**
 * The kit's two tempos. `default`: every motion at the time it was made with. `quick`: the same
 * motions in less time, after Emil Kowalski's rules for interface motion: a list or a menu that opens
 * is in place within 2% by 250 ms and gone by 200 (closing a little faster than opening), a
 * disclosure by 300, a label that changes by 250. Only the time changes, never the shape. The page's tempo is `setGlassTempo`'s
 * (it also marks <html data-glass-tempo>); a component's `tempo` prop overrides it for that one.
 */
export type GlassTempo = 'default' | 'quick'

/** What `quick` plays the motions at. Popups: × their pace. Menu: its spring times (seconds). */
export const QUICK = {
  /** The stretch (Select, Dropdown Menu): 2.12 × as fast opening (in place by 250 ms), 1.12 × closing (gone by 200 ms). */
  stretch: { open: 2.12, close: 1.12 },
  /** The morph (Popover, Dropdown Menu `over`): the way down included, in place by 250 ms; back in by 200 ms. */
  morph: { open: 3.4, close: 2.08 },
  /** The growing menu (Menu): MENU.open and MENU.close in place of Glass HQ's 0.42 and 0.32. */
  menu: { open: 0.4, close: 0.27 },
}

/** The page's tempo. */
export const glassTempo = () => tempoNow

/** Sets the page's tempo, for every component that has no `tempo` of its own. */
export function setGlassTempo(tempo: GlassTempo)

/** Told whenever the page's tempo changes (for React: useGlassTempo in glass-layer.tsx). */
export function onGlassTempo(listener: () => void)

/** A component's tempo: its own `tempo` prop, else the page's. */
export const tempoOf = (own?: GlassTempo) => own ?? tempoNow

/**
 * The CSS times `quick` changes, as custom properties: a label or an icon that changes (GlassSwap,
 * Action Button's letters, a popup control's label). The nearest `data-glass-tempo` decides, so a
 * component's own `tempo` wins over the page's.
 */
export const TEMPO_CSS = `[data-glass-tempo=quick]{--glass-swap-time:.25s;--glass-swap-ease:cubic-bezier(0.23,1,0.32,1);--glass-letter-time:.25s;--glass-letter-ease:cubic-bezier(0.23,1,0.32,1)}

/** A rubber band: a short pull follows almost one to one, a long one nears `limit` and never reaches it. */
export function rubberBand(offset: number, limit: number, resistance = 0.55)

/**
 * The gooey popup: a surface (a list, a menu, a popover) that swells out of its anchor as one
 * body of glass, holds on by a neck that thins and snaps, and plays the same motion backwards to
 * close. Used by GlassPopup (`glass-popup.tsx`). These values are the look: do not tune them casually.
 */
export const GOOEY = {
  /** How heavy the two halves are. Heavier glass is thrown less by a jolt and swings back slower. */
  weight: 6,
  /** The panel opening: speed, and damping (below 1 it overshoots as it lands). */
  openSpeed: 11,
  openDamping: 1,
  /** Closing replays the opening backwards, at closeSpeed / openSpeed × its pace (equal = the same pace). */
  closeSpeed: 26,
  /** The panel lets go of the trigger once it is this far open (0–1). */
  detachAt: 0.1,
  /** How fast the neck thins once it lets go (lower = a slower snap). */
  snapSpeed: 5.6,
  /** Bridge softness in px at full strength, and how far the panel leans back towards the trigger. */
  neckSoftness: 50,
  neckPull: 11,
  /** The jolt when the neck snaps: its strength, how fast it swings, how soon it dies out (higher = sooner). */
  kick: 6,
  recoilSpeed: 4,
  recoilDamping: 1,
  /** How far each half is thrown by a jolt, and how far the trigger sags while attached (px). */
  triggerJolt: 0,
  panelJolt: 0,
  triggerSag: 6,
  /** The list: how far open the panel is when the first option appears (0–1), the delay between options and each one's fade (seconds). */
  itemsAt: 0.85,
  itemsGap: 0.06,
  itemsFade: 0.22,
  /**
   * Small controls only: a single icon, or a label of about five letters (up to roughly twice as
   * wide as they are tall). The bridge is as wide as the whole control there, so it gets its own
   * softness in px (in place of neckSoftness), a fade of that softness towards the control's far
   * edge (0–1, and how far in it recovers, × the height) and a neck no thinner than this × the
   * height, at first and once it has gathered. Wider controls keep the values above.
   */
  smallNeckSoftness: 14,
  smallEdgeFade: 1,
  smallEdgeReach: 0.5,
  smallNeck: 0.6,
  smallNeckWide: 1.2,
}

/**
 * The morphing popup: a control that becomes its surface. The surface (Card's glass, as in the
 * gooey popup) comes out over the control itself: round all the way, a little past its own box,
 * then settled, while the control lets go of its label and its glass gives way to the card. The
 * surface's content comes into focus inside it as it grows. Closing is a calmer motion of its
 * own: the content goes first and the surface slides back into the control, slowing as it lands. Used by GlassPopup with `opening: 'morph'` (`glass-popup.tsx`). These values are the
 * look: do not tune them casually.
 */
export const MORPH = {
  /** The side that grows the most: its speed, and damping (below 1 it lands past the surface and comes back). */
  openSpeed: 30,
  openDamping: 1,
  /** The other side follows on a slower spring with more bounce. */
  crossSpeed: 16,
  crossDamping: 0.58,
  /**
   * While the first side runs ahead of the other, the glass is this much thinner across (× how
   * far ahead, 0–1); as the other catches up and passes it, as much wider.
   */
  pinch: 0,
  /** Corners, frost and the content's focus follow at this speed, without a bounce. */
  calmSpeed: 12,
  /** Closing replays the opening backwards, at this × its pace. */
  closePace: 1.7,
  /** The control's label is gone once the surface is this far out (0–1). */
  labelOut: 0.02,
  /** The content fades in with the calm follow, and is fully visible once that is this far (0–1). */
  contentFade: 0.75,
  /** How soft the label gets as it goes, and the content as it starts (a blur, CSS px). */
  labelBlur: 0,
  contentBlur: 5.5,
  /** How much of the surface's growth the content takes: 1 = it is as small as the glass is, 0 = full size from the start, only cut to the glass. */
  zoom: 1,
  /**
   * Not gooey: the surface and the control are two shapes laid over each other, with a clean
   * edge where they meet. `gooey: 1` melts them there instead, by `softness` CSS px.
   */
  gooey: 0,
  softness: 40,
  /** How the surface starts, in the control's middle: 0 = a circle as tall as the control, 1 = the control's own box. */
  seed: 1,
  /** It stays round all the way until the calm follow is this far (0–1); its own corners come after. */
  cornersFrom: 0.3,
  /**
   * Its weight. At the press the control is thrown down (`kick`: how hard; `throw`: how far a
   * throw of 1 carries it, CSS px) and swings back at `swingSpeed`, dying out by `swingDamping`
   * (below 1 it swings to and fro). Heavier glass is thrown less and swings slower.
   */
  weight: 8,
  kick: 8,
  swingSpeed: 17.5,
  swingDamping: 0.6,
  throw: 80,
  /** The surface comes out this long after the press (seconds): the control is thrown first. */
  openDelay: 0.1,
  /**
   * The surface's way into place: as it grows it is carried up to `drop` CSS px above its place
   * (negative: below), and comes down `dropDelay` seconds after the press on a soft spring
   * (`dropSpeed`; `dropDamping` 1 = no bounce). 0 px = it grows where it is.
   */
  drop: 60,
  dropDelay: 0.2,
  dropSpeed: 9,
  dropDamping: 1,
  /** Asked to close, the surface stays as it is this long (seconds) before it goes back in. */
  closeDelay: 0,
  /**
   * `closeSoft: 1`: closing is a motion of its own (`0`: the opening played backwards). The
   * surface goes back into the control on one spring with no bounce (`closeSpeed`), slowing as it
   * lands, and the control stays still: it is not thrown, does not swell and does not light up. The content
   * does not wait for the glass: it is gone `closeFade` seconds after the close begins. A choice's
   * light comes into the control with the surface and narrows to `closeGlowReach` (× the control's
   * height) as it does, so it does not flood the control. `closeKick`:
   * with the opening played backwards, how much of the throw the control takes once the surface
   * is back in (× `kick`; 0 = it stays still).
   */
  closeSoft: 1,
  closeSpeed: 14,
  closeFade: 0.12,
  closeGlowReach: 1,
  closeKick: 1,
  /** The control's own glass (clear, lit) gives way to the card's between these two points of the calm follow (0–1). */
  frostFrom: 0,
  frostTo: 0.05,
}

/**
 * The growing popup: a control whose glass becomes its menu. The control's own outline is thrown
 * towards where the menu lies (below, above or beside it) and swells into it as it goes: the edge
 * that leads runs on one spring and the size on another, on each of the two axes, so the edge on
 * the control's side is carried along behind the body before it comes back to its place, and the
 * glass lands past the menu and settles. On the way it is a pill, round all the way, and takes
 * the menu's own corners once it is there. The control's label goes at once and its clear glass gives
 * way to the card's early on; the menu's content comes into focus
 * under the glass a little larger than it is, from the edge by the control, and settles to its
 * size. Closing, every spring runs back as one: the shape shrinks into the control, box to box.
 * A close that is interrupted carries on from where it is, at the speed it has. It takes no light
 * from a press (GLOW is not used here). Used by GlassPopup with `opening: 'grow'`
 * (`glass-popup.tsx`). The opening is the context menu of iOS 26, measured frame by frame on a
 * screen recording (the box of the glass, its corners and the size of the content on every frame
 * of five openings) and played over this menu's own time; the springs below are the fits. The
 * growing shape itself, and what lies on it, came with Glass HQ's liquid-glass 0.0.2 (MIT,
 * https://github.com/Glass-HQ/liquid-glass). These values are the look: do not tune them casually.
 */
export const MENU = {
  /**
   * The pace of the opening, a spring's period in seconds (`open`) and its bounce: what lies on
   * the glass follows it (the label, the content, the frost, the corners). 0.94 settles in about
   * 0.59 s, as Popover's shape does.
   */
  open: 0.94,
  openBounce: 0.18,
  /** Closing: one spring for everything. 0.56 settles in about 0.42 s, as Popover's closing does. */
  close: 0.56,
  closeBounce: 0.1,
  /**
   * The shape, opening, along the way to the menu: the edge that leads (`reach`, a period in
   * seconds, and how far past the menu it lands, `reachBounce`) and the size (`size`,
   * `sizeBounce`). The size is there first and the edge lands past its place, so the whole body
   * is thrown past the menu and comes back.
   */
  reach: 0.43,
  reachBounce: 0.47,
  size: 0.33,
  sizeBounce: 0,
  /** The same across it: slower, and only a little past the menu. */
  reachAcross: 0.54,
  reachAcrossBounce: 0.28,
  sizeAcross: 0.58,
  sizeAcrossBounce: 0.2,
  /**
   * On the way the corners stay round: no tighter than `round` × the shape's shorter side (0.5: a
   * pill), until the pace is `roundFrom` of the way (0–1), easing to the menu's own corners by `roundUntil`.
   */
  round: 0.5,
  roundFrom: 0.55,
  roundUntil: 0.85,
  /** The control's label goes between these two points of the way (0–1), softening by `labelBlur` CSS px. */
  labelFrom: 0.01,
  labelTo: 0.12,
  labelBlur: 3,
  /** The menu's content shows between these two points, coming out of a blur of `contentBlur` CSS px (0 = none: the cheapest). */
  contentFrom: 0.3,
  contentTo: 0.7,
  /** Closing, the content does not wait for the glass: it is gone this long (seconds) after the close begins. */
  closeFade: 0.12,
  contentBlur: 8,
  /**
   * The content shows larger than it is by `contentZoom` (0.2: a fifth), from the edge by the
   * control, and is its own size by the end of the way; it starts to settle `contentZoomFrom` of the way along.
   */
  contentZoom: 0.22,
  contentZoomFrom: 0.45,
  /** The control's glass (clear, lit) gives way to the card's between these two points. */
  frostFrom: 0,
  frostTo: 0.3,
}

export const lerp =(a: number, b: number, t: number) => a + (b - a) * t

export const clamp = (v: number, a = 0, b = 1) => Math.max(a, Math.min(b, v))

export const smooth = (a: number, b: number, v: number) => {
  const t = clamp((v - a) / (b - a))
  return t * t * (3 - 2 * t)
}

export const mixRgb = (a: Rgb, b: Rgb, t: number): Rgb => [lerp(a[0], b[0], t), lerp(a[1], b[1], t), lerp(a[2], b[2], t)]

export const rgbCss = (c: Rgb) => `rgb(${Math.round(c[0] * 255)} ${Math.round(c[1] * 255)} ${Math.round(c[2] * 255)})`

/** The colour an element sits on: the first ancestor with a painted background. */
export function surfaceColorOf(el: Element | null): string

/** The lens is designed 120 units tall; every optic below is in those units. */
export const DESIGN_HEIGHT = 120

/** The shared engine (created on first use, client only). `null` = no WebGL2: use the CSS look. */
export function getGlassEngine(): GlassEngine | null
```

## 4. Shaders (GLSL ES 3.00, `#version 300 es`)

| File | Shaders |
| --- | --- |
| `engine.ts` | `VERTEX` (full-screen triangle, `in vec2 a`), `MIX` (blends two pictures of the surroundings: `uWas`, `uNext`, `uMix`), `FRAGMENT` (the lens; ~38 KB) |
| `controls/glass/runtime.ts` | `VERTEX`, `FRAGMENT` (uniform block `Lens` std140 + `uBack`, `uFront`) |
| `glass-gather.ts` | `VERTEX`, `FRAGMENT` (page lean/gather) |
| `glass-wave-renderer.ts` | `VERT`, `BLUR_FRAG`, `COPY_FRAG`, `MAIN_FRAG`, `DOT_VERT`, `DOT_FRAG` |
| `glass-carousel.tsx` | `BEND_VERTEX`, `BEND_FRAGMENT`, `SOFT_FRAGMENT` (the thick end-glass of a carousel) |
| `glass-sweep.ts` | `VERTEX`, `FRAGMENT` (WebGL1-style `attribute`, `precision mediump float`) |

**The lens `FRAGMENT` (engine.ts)** — structure: backdrop sampling (`backdrop`, `around`, `frosted` = gaussian blur by 32 golden-angle taps out to 2.5 σ reading matching mips, `bent` = sharp bend with chromatic split) → shape SDFs (`roundRect`, `bodyRect` with per-corner radii, `melt` smooth union, droplets `bodyShape`/`blobSoft`, neighbours `nearBox` for COHESION, `shape`, `caster`, `field`) → bevel `height()` and the three bend modes (`edge` default, `radial`, `bezel`) → frost (`frostedRadial`, `frostPicture`, `frostDeep`: a pre-pass picture at a fraction of the size for large glass) → rim line, fresnel, inner shading, top reflection, warm caustic, rim mirror of the surroundings → light of a press (`uGlow`, `uLight`) → border/outline → tint/saturation → drop shadow (tight + ambient, faded before the canvas edge). Uniforms:

```glsl
uniform vec2 uSize, uCenter, uHalf, uLightDir, uRoom;
uniform float uUnit, uDevicePx, uRadius, uBevel, uBodyX, uBand, uFieldRadius;
uniform vec4 uCorners, uFieldCorners;
uniform vec3 uDrop;
uniform vec4 uDrops[4];
uniform float uDropCount;
uniform vec4 uBlob;
uniform vec2 uBlobShape, uBlobNeck, uBlobFade;
uniform float uRim, uCaustic, uInner, uTopRefl, uTopBase, uRimWidth, uFresnel;
uniform float uShadow, uShadowSoft, uShadowOffset, uShadowFlush;
uniform float uLightMix, uEdgeClear;
uniform vec3 uSurface, uColor, uBorder;
uniform float uBorderWidth, uBorderAlpha;
uniform vec4 uOutline;
uniform float uOutlineWidth;
uniform sampler2D uBack, uFront;
uniform float uTextured, uRefract, uMag, uDisp, uBlurCenter, uBlurEdge, uBlurShift, uFrost, uFrostBlur, uFrostMix;
uniform float uFrostEdge, uSaturation, uBendCurve, uEdgeBand;
uniform vec2 uRadial;
uniform vec4 uBezel;
uniform float uBezelShine;
uniform vec4 uGlow;
uniform vec2 uGlowHalo;
uniform float uGlowBlob;
uniform vec4 uLight;
uniform vec4 uBlobMat;
uniform vec4 uBlobLine;
uniform vec4 uBlobLook;
uniform sampler2D uFrostPic;
uniform vec4 uFrostPass;
uniform float uBackSkip;
uniform float uCssPx;
uniform sampler2D uAround;
uniform vec4 uAroundBox;
uniform float uAroundScale, uReach;
uniform vec4 uMirror, uSeen;
uniform vec2 uBounce;
uniform float uFall, uSoft;
uniform vec2 uUnder;
uniform float uNearCount;
uniform vec4 uNear[4], uNearShape[4], uNearTint[4], uNearLine[4], uNearLook[4], uNearShade[4], uNearMirror[4], uNearGlow[4], uNearLight[4];
uniform vec2 uNearPair[4];
uniform float uNearFade;
```

**Controls shader (runtime.ts)** — uniforms: `uniform sampler2D uBack; ; uniform sampler2D uFront;` (plus the std140 block `Lens`).

**Gather shader (glass-gather.ts)**:

```glsl
uniform sampler2D uPage;
uniform vec2  uRes;     // the field, CSS px
uniform float uDpr;
uniform vec2  uO;       // the point, CSS px from the field's top left
uniform float uSpan;    // the length the lean is measured by, CSS px
uniform float uReach;   // where the field ends, CSS px from the point
uniform float uScale;   // 0..1, how hard the page moves, by the span
uniform float uGather;  // 0..1, pull towards the point (a lean its caller drives: up to 2)
uniform float uHaze;    // 0..1, how much the gather softens
uniform float uFront;   // the crest, CSS px from the point
uniform float uWidth;   // crest half-width, CSS px
uniform float uRing;    // 0..1, ripple strength (fades as it travels)
uniform vec2  uLean;    // the pull at the point, and the share of the span it fades over
uniform vec4  uWave;    // the haze, the crest, the trough and the wake, CSS px
uniform float uSplit;   // how far apart the colours are read at the crest, CSS px
uniform vec4  uKeep;    // what is left as it is: its centre and its half size, CSS px (no size: nothing is)
uniform float uKeepR;   // its corner radius, CSS px
uniform float uKeepSoft; // how far in from its edge the picture fades out, CSS px (0: at the edge)
```

**Sweep shader (glass-sweep.ts)** and wave renderer shaders: see the files; main uniforms of the sweep FRAGMENT are `uRes, uTime, uProgress, uAlpha, uTight, uTravel, uFrom (0 top, 1 bottom, 2 left, 3 right, 4 ring), uOrigin, uEdge, uWake, …`.

## 5. Hooks, utilities, state (signatures verbatim)

```ts
// glass-popup.tsx
/** One gooey popup: hand the result to its GlassPopupAnchor and GlassPopupSurface. `matchWidth` keeps the surface as wide as the anchor; `opening` picks the motion (see GlassPopupOpening) and `from` the way a morphing surface comes in (see GlassPopupFrom). */
export function useGlassPopup({ matchWidth = false, opening = 'stretch', from = 'top', tempo }: { matchWidth?: boolean; opening?: GlassPopupOpening; from?: GlassPopupFrom; tempo?: GlassTempo } = {}): GlassPopup

// glass-layer.tsx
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

// controls/glass/useGlassCanvas.ts
/**
 * Registers a canvas with the shared glass renderer. The spec is read fresh every
 * frame, so callers keep animation state in refs and simply return a new spec.
 */
export function useGlassCanvas(spec: GlassViewSpec)

// controls/Checkbox.tsx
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

// controls/shared.ts
// Mirrors a prop into local state so a component stays interactive on the
// canvas without a handler, yet still follows the prop when it changes.
export function useSyncedState<T>(value: T, onChange?: (value: T) => void)

// controls/shared.ts
// Tracks an element's border-box size (0 × 0 until mounted).
export function useElementSize<T extends HTMLElement>()
```

Other public helpers: `getGlassEngine()`, `setGlassTempo(tempo)`, `glassTempo()`, `onGlassTempo(listener)`, `tempoOf(own?)`, `QUICK`, `followGlass`, `lightGlass`, `whenSettled`, `rubberBand`, `stepSpring`, `surfaceColorOf`, `cohesionSoftness`, `drawDom`, `drawAround`, `gatherPage`, `leanPage`, `warmLean`, `canGather`, `sweepPage`, `sweepFrom`, `pullPage`, `createAccordionController`, `createCarouselController`, `toast()` (see components.md and the exact files).

**Tempo**: `default` (each motion at the speed it was made with) or `quick` (Emil Kowalski's timings: labels/icons that change come in over 250 ms instead of ~400). Set per component with `tempo` or for the page once with `setGlassTempo('quick')`; the prop wins.

## 6. Glass optics / props shared by all glass (verbatim types in components.md → "glass-layer.tsx")

`GlassMaterial = 'clear' | 'tinted'`; `GlassDroplet = 'none' | 'apart' | 'merged'`; `GlassOptics` (tintColor, border/outline colour+alpha+width, frostMix, frostEdge, saturation, clearBlur(+Edge), refraction, bendMode `edge|radial|bezel`, bendDepth, bendCurve, dispersion, magnify, zoom, rimShine, light, rim, rimWidth, bevel, fresnel, inner, reflection, caustic, mirror, cursorLight, shadow(+Softness/Offset/Flush), `dark` overrides); `GlassLayerProps` (material, droplet, tint, blur, backdrop, live, slack, except, trigger, disabled, swell, pulse, pulseHold, pull, restHeight, optics).

Default tint/blur by component: Card `TINT 0.85`, `BLUR 3` (docs: 0.85 white on light, 0.62 dark grey on dark); Dialog, Accordion, Toast `TINT 0.6`, `BLUR 10.25`; Popup surfaces `TINT 0.6`. Per-component CSS variables to tune them: `--glass-card-tint`, `--glass-card-tint-dark`, `--glass-card-blur`, `--glass-accordion-tint/-blur`, `--glass-toast-tint/-blur`, `--glass-dialog-dim`.

### Size scale (rows have ONE height)

| Row | GlassButton / GlassActionButton / GlassButtonGroup | GlassTabs | GlassSlideToConfirm | GlassSelect / GlassSearch |
| --- | --- | --- | --- | --- |
| 32 px | `sm` | — (`sm` = 36) | — | — |
| 40 px | `md` | `md` | `sm` | — |
| 48 px | `lg` | `lg` | `md` | always (no `size`) |
| 64 px | `xl` (Button only) | | | |

GlassButton sizes (verbatim): `sm: 'h-8 gap-1.5 px-4 text-[13px] [&_svg]:size-3.5'`, `md: 'h-10 gap-2 px-5 text-sm [&_svg]:size-4'`, `lg: 'h-12 gap-2 px-6 text-[15px] [&_svg]:size-[18px]'`, `xl: 'h-16 gap-2.5 px-8 text-lg [&_svg]:size-5'`. Button Group items: `sm h-7`, `md h-8`, `lg h-10` inside a body with padding `p-0.5` / `p-1` / `p-1` (stacked radii `16/20/24 px`). Switch `22/28/36 px`, Checkbox `18/22/28 px`. GlassSelect is `256 px` wide unless `className` sets a width.

### Corner radius
Pill (`rounded-full`) by default for Button/Action Button/Tabs/Badge/Group; a `rounded-*` class in `className` replaces it. Stacked Button Group: 16/20/24 px. Slides/accordion tiles/dialog follow their own files. Never override a glass control's height or scale it.

## 7. CSS the kit injects (verbatim)

`GLASS_CSS` (injected by `GlassStyles`; includes `TEMPO_CSS`):

```ts
export const GLASS_CSS = `
${TEMPO_CSS}
/* Layered, so a utility class on the host (absolute, fixed) still wins over relative. */
@layer components{:where([data-glass-host]){position:relative;isolation:isolate}}
/* Unlayered on purpose: once the glass draws, it must beat the host's own fill utilities. */
/* No grey flash on a tap: the glass answers the press itself. */
[data-glass-host],[data-glass-anchor]{-webkit-tap-highlight-color:transparent}
[data-glass-host][data-glass-ready]{background:transparent!important;border-color:transparent!important;box-shadow:none!important;-webkit-backdrop-filter:none!important;backdrop-filter:none!important}
@keyframes glass-marquee{to{transform:translateX(-50%)}}
[data-glass-marquee]{animation:glass-marquee var(--glass-marquee-duration,5s) linear infinite}
/* Swapped labels and icons rise from a soft blur; a check draws itself in. */
@keyframes glass-in{from{opacity:0;filter:blur(3px);transform:translateY(4px)}}
[data-glass-in]{animation:glass-in var(--glass-swap-time,.38s) var(--glass-swap-ease,cubic-bezier(.2,.8,.2,1)) both}
/* What a button says changes letter by letter, each letter out of a blur and the dark (GlassSwap). */
@keyframes glass-letter{from{opacity:0;filter:blur(10px) brightness(0)}}
[data-glass-letter]{animation:glass-letter var(--glass-letter-time,.4s) var(--glass-letter-ease,ease-out) both;animation-delay:calc(var(--glass-c,0) * .01s)}
@keyframes glass-draw{from{stroke-dashoffset:25}}
[data-glass-draw]{stroke-dasharray:25;animation:glass-draw .42s cubic-bezier(.65,0,.35,1) .12s both}
@keyframes glass-spin{to{transform:rotate(1turn)}}
[data-glass-spin]{animation:glass-spin .8s linear infinite}
[data-glass-ready] [data-glass-fallback]{visibility:hidden}
/* A hidden fallback stops moving too. Its marquee ran on unseen, on the main thread, and made the browser work out the page's layers again on every frame of anything else on the page. */
[data-glass-ready] [data-glass-fallback] [data-glass-marquee]{animation:none}
/* Reduced motion keeps what is not movement: a swap fades, a spinner breathes instead of turning. */
@keyframes glass-fade{from{opacity:0}}
@keyframes glass-breathe{50%{opacity:.35}}
@media (prefers-reduced-motion:reduce){[data-glass-marquee],[data-glass-draw]{animation:none}[data-glass-in],[data-glass-letter]{animation:glass-fade .15s ease-out both}[data-glass-spin]{animation:glass-breathe 1.6s ease-in-out infinite}}
`

```

`TEMPO_CSS`:

```ts
/**
 * The CSS times `quick` changes, as custom properties: a label or an icon that changes (GlassSwap,
 * Action Button's letters, a popup control's label). The nearest `data-glass-tempo` decides, so a
 * component's own `tempo` wins over the page's.
 */
export const TEMPO_CSS = `[data-glass-tempo=quick]{--glass-swap-time:.25s;--glass-swap-ease:cubic-bezier(0.23,1,0.32,1);--glass-letter-time:.25s;--glass-letter-ease:cubic-bezier(0.23,1,0.32,1)}
```

`SWEEP_CSS` (View Transitions for `sweepPage`):

```ts
export const SWEEP_CSS = `
html[data-sweep] { view-transition-name: root !important; }
html[data-sweep] [data-sweep-unnamed] { view-transition-name: none !important; }
html[data-sweep] [data-glass-gather] { view-transition-name: sweep-lean !important; }
html[data-sweep] [data-sweep-band] { view-transition-name: sweep-band !important; }
html[data-sweep] [data-sweep-kept] { view-transition-name: sweep-keep !important; }
@keyframes sweep-hold { from { opacity: 1; } to { opacity: 1; } }
html[data-sweep]::view-transition { pointer-events: none; }
html[data-sweep]::view-transition-group(*) { animation: sweep-hold 86400s linear both; }
html[data-sweep]::view-transition-image-pair(*) { isolation: auto; }
html[data-sweep]::view-transition-old(*),
html[data-sweep]::view-transition-new(*) { animation: none; mix-blend-mode: normal; opacity: 1; }
html[data-sweep]::view-transition-old(root) { z-index: 2; }
html[data-sweep]::view-transition-new(root) { z-index: 1; }
html[data-sweep]::view-transition-group(sweep-lean) { z-index: 2147483645; }
html[data-sweep]::view-transition-group(sweep-band) { z-index: 2147483646; }
html[data-sweep]::view-transition-group(sweep-keep) { z-index: 2147483647; }
html[data-sweep]::view-transition-old(sweep-lean),
html[data-sweep]::view-transition-old(sweep-band),
html[data-sweep]::view-transition-old(sweep-keep) { display: none; }
html[data-sweep]::view-transition-old(sweep-keep):only-child { display: block; }
`

```

### CSS custom properties the kit reads or sets
`--glass-surface`, `--glass-swap-time`, `--glass-swap-ease`, `--glass-letter-time`, `--glass-letter-ease`, `--glass-accordion-tint`, `--glass-accordion-blur`, `--glass-c`, `--glass-bend`, `--glass-open`, `--glass-gap`, `--glass-card-tint`, `--glass-card-blur`, `--glass-card-tint-dark`, `--glass-carousel-bend`, `--glass-carousel-meet`, `--glass-carousel-slide`, `--glass-carousel-pad`, `--glass-drop-size`, `--glass-drop-out`, `--glass-dialog-dim`, `--glass-i`, `--glass-drop-x`, `--glass-marquee-duration`, `--glass-tint`, `--glass-ride-x`, `--glass-ride-y`, `--glass-zoom`, `--glass-clip`, `--glass-soft`, `--glass-list-lit`, `--glass-out`, `--glass-in`, `--glass-items`, `--glass-fade`, `--glass-base`, `--glass-sway-y`, `--glass-sway-sx`, `--glass-sway-sy`, `--glass-lit`, `--glass-label-blur`, `--glass-label`, `--glass-at`, `--glass-search-from`, `--glass-search-ms`, `--glass-slide-ink`, `--glass-toast-tint`, `--glass-toast-blur`, `--glass-toast-open`, `--glass-toast-index`, `--glass-toast-offset`, `--glass-toast-count`, `--glass-toast-stack`, `--glass-toast-gap`, `--glass-toast-head`, `--glass-toast-after`, `--glass-toast-wait`, `--glass-toast-time`, `--glass-toast-spring`, `--glass-toast-from`, `--glass-toast-leave-scale`, `--glass-toast-leave`, `--glass-toast-behind`, `--glass-toast-leave-blur`.
The documented one for users is **`--glass-tint`**; `--glass-open` keeps a Button Group item's reveal word open (`className="sm:[--glass-open:1]"`); `--glass-bend` is set on a host during a `pulse` (use `scale: var(--glass-bend, 1)` on content that stretches with it); `--glass-surface` is what the controls' glass bends where nothing is drawn (the site sets it to its stage colour). The rest are internal motion variables — leave them.

### Keyframes / motion CSS
`glass-marquee`, `glass-in` (swap: from blur 3 px + 4 px rise, `--glass-swap-time .38s`, `--glass-swap-ease cubic-bezier(.2,.8,.2,1)`), `glass-letter` (letter-by-letter from blur 10 px + brightness 0, `--glass-letter-time .4s`), `glass-draw` (check draws itself, .42 s `cubic-bezier(.65,0,.35,1)`), `glass-spin` (.8 s linear), `glass-fade`, `glass-breathe`. Under `prefers-reduced-motion: reduce`: marquee/draw stop; swaps fade in .15 s; spinner breathes (1.6 s).

## 8. Colour tokens

### 8a. Controls' tokens (`controls/glass/tokens.ts`, verbatim) — Slider, Switch, Checkbox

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

export function hexToRgb(hex: string): [number, number, number] {
  const h = hex.replace('#', '')
  const n = parseInt(h.length === 3 ? h.replace(/./g, '$&$&') : h.slice(0, 6), 16)
  return [((n >> 16) & 255) / 255, ((n >> 8) & 255) / 255, (n & 255) / 255]
}
```

Each control also takes `theme?: 'light' | 'dark'` and `color?` (colour of the on-track / fill / checked box: hex, rgb() or a named colour — **not** a CSS variable; **default is the kit's blue `#3291FF`**).

### 8b. Controls' springs and optics (`controls/glass/physics.ts`, verbatim)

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

### 8c. Docs-site tokens (`src/styles.css`, verbatim) — Tailwind v4 `@theme`, light and dark

This is the **site chrome** of the upstream docs (typography scale, easings, surface/text/border tokens, light and `[data-theme='dark']`). It is the reference for type, spacing-free tokens and light/dark behaviour; it is not copied into a project by the kit.

```css
@import 'tailwindcss';

/* `dark:` follows <html data-theme="dark"> (set before paint by site/head-script.ts). */
@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));

@theme {
  --font-sans: 'Geist', ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif;
  /* Display: page titles and landing headings only. One weight (400), so never pair with font-semibold. */
  --font-display: 'Cal Sans', 'Geist', ui-sans-serif, system-ui, sans-serif;
  --font-mono: 'Geist Mono', ui-monospace, 'SF Mono', Menlo, Consolas, monospace;

  /* Type scale: one size per role, in rem so the reader's font size still applies. Tailwind's
     own sizes (text-sm…) stay untouched: the demos use them and must match users' projects.
     Display sizes on the landing page are one-offs. Register new names in src/lib/utils.ts. */
  --text-micro: 0.6875rem; /* 11px: badges, mono tags */
  --text-micro--line-height: 1.5;
  --text-caption: 0.75rem; /* 12px: captions, eyebrows, meta */
  --text-caption--line-height: 1.5;
  --text-ui: 0.8125rem; /* 13px: controls, navigation, tables, code */
  --text-ui--line-height: 1.5;
  --text-body-sm: 0.875rem; /* 14px: short secondary text */
  --text-body-sm--line-height: 1.5;
  --text-body: 0.9375rem; /* 15px: running text */
  --text-body--line-height: 1.7;
  --text-lead: 1.0625rem; /* 17px: page descriptions */
  --text-lead--line-height: 1.6;
  --text-title: 1.375rem; /* 22px: section headings */
  --text-title--line-height: 1.25;

  /* Motion. Enter/exit: --ease-out. On-screen moves: --ease-in-out. Sliding highlights: --ease-drawer. */
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
  --ease-css: cubic-bezier(0.25, 0.1, 0.25, 1);
}

/* Site tokens. The glass reads its surface from the nearest opaque background, so
   previews just sit on --stage. Every text token clears 4.5:1 on the surfaces it is used on. */
:root {
  /* Height of the band above the header (site/gaza-band.tsx; on the landing page only). */
  --band: 2.25rem;
  --background: #fbfbfc;
  --foreground: #0b0b0c;
  --muted: #f3f3f5;
  --muted-foreground: #66666e;
  /* Tertiary text: 4.5:1 on every surface but the stage. */
  --faint: #6e6e75;
  --border: rgba(0, 0, 0, 0.08);
  --border-strong: rgba(0, 0, 0, 0.14);
  --stage: #ececee;
  --code: #f6f6f7;
  --surface: #ffffff;

  /* The brand blue: text selection. Focus rings use --ring (3:1 on every surface). */
  --brand: #3291ff;
  --ring: #2788f5;

  /* The frame: rails and dividers, and the rivets where they meet. */
  --rail: rgba(10, 20, 40, 0.075);
  --node: rgba(10, 20, 40, 0.2);

  --kind-new: #007044;
  --kind-improved: #1b5bcc;
  --kind-fixed: #954f00;
  --kind-removed: #b4234a;

  --tok-keyword: #b4237e;
  --tok-string: #0a7d55;
  --tok-tag: #2463d6;
  --tok-attr: #8a4f00;
  --tok-comment: #707078;

  /* shadcn/ui roles (src/components/ui), pointed at the site tokens. `accent` is shadcn's
     hover surface, not a hue; the brand blue is --brand. */
  --card: var(--surface);
  --card-foreground: var(--foreground);
  --popover: var(--background);
  --popover-foreground: var(--foreground);
  --primary: var(--foreground);
  --primary-foreground: var(--background);
  --secondary: var(--muted);
  --secondary-foreground: var(--foreground);
  --accent: var(--muted);
  --accent-foreground: var(--foreground);
  --destructive: var(--kind-removed);
  --input: var(--border-strong);

  interpolate-size: allow-keywords;
}

[data-theme='dark'] {
  --background: #08090a;
  --foreground: #f4f4f5;
  --muted: #131416;
  --muted-foreground: #8e8f98;
  --faint: #7c7d85;
  --border: rgba(255, 255, 255, 0.075);
  --border-strong: rgba(255, 255, 255, 0.14);
  --stage: #121315;
  --code: #0d0e10;
  --surface: #0d0e10;

  --ring: #3291ff;

  --rail: rgba(220, 230, 255, 0.08);
  --node: rgba(220, 230, 255, 0.24);

  --kind-new: #4fd6a0;
  --kind-improved: #7cb0ff;
  --kind-fixed: #f2c27b;
  --kind-removed: #f58aa6;

  --tok-keyword: #f37ac2;
  --tok-string: #6fd3a3;
  --tok-tag: #7cb0ff;
  --tok-attr: #f2c27b;
  --tok-comment: #7b7b85;
}

```

Type scale (rem, so the reader's font size still applies): `text-micro 11`, `caption 12`, `ui 13`, `body-sm 14`, `body 15`, `lead 17`, `title 22` px. Never redefine Tailwind's own `text-sm…` or radii (the demos use them). Page titles use `font-display` (Cal Sans, one weight, no `font-semibold`); everything else Geist; code Geist Mono. Press feedback on pressable chrome: `scale 0.96`. Easings: `--ease-out cubic-bezier(0.23,1,0.32,1)` (enter/exit), `--ease-in-out cubic-bezier(0.77,0,0.175,1)` (on-screen moves), `--ease-drawer cubic-bezier(0.32,0.72,0,1)` (sliding highlights), `--ease-css cubic-bezier(0.25,0.1,0.25,1)`.

### 8d. Dark mode
Glass reads its colours from your CSS (the nearest opaque background and the element's own colours), so it follows any theme system. The docs site uses `<html data-theme="dark">` with `@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *))`. Clear glass chooses its text colour from the tone it ends up in (`data-glass-tone`), so labels stay legible on light and dark backdrops. Controls take `theme="light" | "dark"`.

## 9. Neutral-palette adaptation (rule of this skill)

The user's rule: **white, black and greys only** (Apple-like). The kit's *own* neutrals are: tokens `--background #fbfbfc / #08090a`, `--foreground #0b0b0c / #f4f4f5`, `--muted #f3f3f5 / #131416`, `--muted-foreground #66666e / #8e8f98`, `--faint #6e6e75 / #7c7d85`, `--border rgba(0,0,0,.08) / rgba(255,255,255,.075)`, `--border-strong`, `--stage #ececee / #121315`, `--surface #fff / #0d0e10`, `--code`, controls' `surface/track/frost*/text/textMuted/well` (all neutral), `text-neutral-900`/`white` in the fallbacks.
The kit's **hues** — do not let them reach a neutral UI; override through documented props where one exists:

| Hue in the kit | Where | Neutral override (documented props only) |
| --- | --- | --- |
| `#3291FF` accent / `--brand #3291ff` / `--ring #2788f5` | Switch, Checkbox, RangeSlider default `color`; docs-site selection/focus tokens | pass `color` (e.g. `#1d1d1f` / `#8e8e93`) |
| `bg-[#3291FF]` | GlassBadge host fill; GlassSlideToConfirm default `fillClassName` | `fillClassName="bg-neutral-900 text-white"` (Slide). Badge: its host class carries `bg-[#3291FF]` and has no colour prop (only `dotColor`, `tint`, `speed`, `className`): try a `bg-*` class in `className` and verify visually; if it does not take, report it and ask — do not edit the file |
| blue focus ring `ring-[#3291FF]` / `outline-[#3291FF]` | focus styles baked into Button, Button Group, Dropdown, Popover, Menu, Select, Search, Tabs, Toast, controls' `focusRing` | **no prop**: baked into the verbatim files. Do NOT edit the files on your own; tell the user and ask first |
| `red-600/400` | Menu `data-destructive` items, Slide failed label | only appears for destructive/failed states; ask before using |
| `--kind-new/improved/fixed/removed`, `--tok-*` | docs-site release pills and code highlighting | not part of the kit: never use |
| Demo backdrops (coloured shapes, wallpapers) | `src/docs/demos/*` | clear glass needs *something* to bend: use flat black/white/grey shapes, lines and text (no gradients, images or SVG behind demo glass) |

Neutral rules of thumb: clear glass over a flat single neutral reads as a grey pill → use `material="tinted"` with a `bg-white`/`bg-neutral-*`/`bg-black` class, or place it over neutral shapes/text. Tinted glass takes the host's own `bg-*` colour.

### Hue inventory (every non-comment line in the kit files that hard-codes `#3291FF` or a Tailwind hue; at this commit)

```
controls/RangeSlider.tsx:220: className="relative flex-1 cursor-grab touch-pan-y [-webkit-tap-highlight-color:transparent] rounded-full select-none active:curso
controls/glass/tokens.ts:21: accent: '#3291FF',
controls/glass/tokens.ts:32: accent: '#3291FF',
controls/shared.ts:21: 'focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#3291FF]'
glass-accordion.tsx:197: 'flex h-14 w-max origin-left cursor-pointer items-center gap-3 rounded-[inherit] ps-3.5 pe-8 text-left text-base font-medium white
glass-accordion.tsx:199: 'flex h-14 w-max origin-left cursor-pointer items-center gap-3 rounded-[inherit] ps-3.5 pe-8 text-left text-base font-medium white
glass-accordion.tsx:202: 'group/panel absolute start-0 top-0 w-max max-w-[min(25rem,100cqw-5rem)] rounded-[inherit] outline-none transition-[visibility] du
glass-accordion.tsx:204: 'group/panel absolute start-0 top-0 w-max max-w-[min(25rem,100cqw-5rem)] rounded-[inherit] outline-none transition-[visibility] du
glass-accordion.tsx:745: className={`group/trigger flex flex-1 cursor-pointer items-start justify-between gap-4 rounded-lg py-2.5 text-left text-base font-
glass-action-button.tsx:310: className={`inline-flex shrink-0 cursor-pointer items-center rounded-full font-semibold whitespace-nowrap outline-none select-none
glass-badge.tsx:248: className={`pointer-events-none inline-flex h-[22px] w-16 items-center overflow-visible rounded-full bg-[#3291FF] text-xs leading-
glass-button-group.tsx:208: const classes = `inline-flex shrink-0 cursor-pointer items-center justify-center rounded-full ${items[size]} outline-none focus-vi
glass-button.tsx:82: const classes = `inline-flex shrink-0 cursor-pointer items-center justify-center ${corners} font-semibold whitespace-nowrap select
glass-carousel.tsx:1473: className={`group/glass-carousel-dot grid shrink-0 cursor-pointer place-items-center rounded-full outline-none [-webkit-tap-highli
glass-date-reel.tsx:834: className="absolute inset-0 z-[3] size-full cursor-[inherit] appearance-none rounded-xl bg-transparent text-transparent caret-tran
glass-dialog.tsx:117: 'inline-flex h-12 cursor-pointer items-center justify-center gap-2 rounded-full px-5 text-[15px] font-semibold whitespace-nowrap o
glass-dropdown-menu.tsx:88: className={`inline-flex h-10 shrink-0 cursor-pointer items-center justify-center gap-2 rounded-full border border-black/10 bg-whit
glass-dropdown-menu.tsx:128: className={`relative flex h-10 cursor-pointer items-center gap-2.5 rounded-2xl px-3.5 font-medium whitespace-nowrap outline-none s
glass-input.tsx:290: className={`absolute top-1/2 -translate-y-1/2 ${material === 'clear' ? '-right-px' : 'right-0'} grid cursor-pointer place-items-ce
glass-menu.tsx:117: className={`inline-flex h-12 shrink-0 cursor-pointer items-center justify-center gap-2 rounded-full border border-black/10 bg-whit
glass-menu.tsx:145: return <MenuItem className={`${ROW} data-[destructive]:text-red-600 group-data-[glass-tone=dark]/glass:data-[destructive]:text-red
glass-menu.tsx:218: const tone = 'data-[glass-tone=dark]:[&_[data-destructive]]:text-red-400'
glass-popover.tsx:88: className={`inline-flex h-12 shrink-0 cursor-pointer items-center justify-center gap-2 rounded-full border border-black/10 bg-whit
glass-popover.tsx:142: className={`inline-flex h-10 shrink-0 cursor-pointer items-center justify-center gap-2 rounded-full px-5 text-sm font-semibold whi
glass-search.tsx:569: className="inline-flex h-7 shrink-0 cursor-pointer items-center gap-1.5 rounded-full bg-current/10 pr-2.5 pl-2 text-[13px] font-me
glass-search.tsx:635: className="inline-flex h-7 shrink-0 cursor-pointer items-center gap-1.5 rounded-full bg-current/10 pr-2.5 pl-2 text-[13px] font-me
glass-search.tsx:682: className={`absolute top-0 grid size-12 cursor-pointer place-items-center rounded-full outline-none focus-visible:outline-2 focus-
glass-select.tsx:53: className="flex h-12 w-full cursor-pointer items-center justify-between rounded-full border border-black/10 bg-white/60 pr-4 pl-5 
glass-slide-to-confirm.tsx:212: fillClassName = 'bg-[#3291FF] text-white',
glass-slide-to-confirm.tsx:1040: className={`relative isolate block w-full cursor-grab touch-pan-y [-webkit-tap-highlight-color:transparent] rounded-full font-medi
glass-slide-to-confirm.tsx:1055: <span aria-hidden data-glass-slide="label" className={`${centered} inset-y-0 right-0 ${s.label} ${failed ? 'text-red-600 dark:text
glass-tabs.tsx:86: className={`relative inline-flex cursor-pointer items-center justify-center rounded-full font-semibold whitespace-nowrap transitio
glass-toast.tsx:231: 'inline-flex h-8 shrink-0 cursor-pointer items-center justify-center rounded-full px-3.5 text-[13px] font-semibold whitespace-nowr
glass-toast.tsx:667: className={`group/toast ${side === 'top' ? FROM_TOP : FROM_BOTTOM} ${PLACE} ${MOTION} ${corners} ${FALLBACK} text-sm outline-none 
glass-toast.tsx:737: className="absolute -top-1.5 -left-1.5 z-[1] grid size-5.5 cursor-pointer place-items-center rounded-full bg-white text-neutral-60
```
