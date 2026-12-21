# Liquid Glass UI/UX — AI skill

A skill (Cursor / Grok Bot / any agent that reads `SKILL.md`) that makes an assistant apply the **Liquid Glass** design system faithfully: React components drawn in WebGL2 with real refraction, one verb each, behaviour from UI SDK, neutral Apple-style palette.

It is based 100% on the official repository **[bilalgursen/liquid-glass](https://github.com/bilalgursen/liquid-glass)** (MIT) at commit `eb79ea775ff7f099145a2731c4468dc756337fbf` (2026-12-16) and its docs at https://liquidglass.onemorethink.dev/docs. Nothing is invented: every component, prop type, constant and rule comes from that repo.

## What is inside

| File | Content |
| --- | --- |
| `SKILL.md` | Fidelity rules, neutral-palette rule, workflow, "pick by the verb" table, install/setup, complete catalogue and layout rules, UX patterns, verification checklist |
| `references/components.md` | Technical sheet of every component and building block: file, import, install item, closure files, npm packages, exact exported TypeScript, props tables, usage, accessibility, demos |
| `references/engine-and-tokens.md` | WebGL2 engine, shaders, hooks, tempo, fallbacks, DOM contract, optics, size/radius scales, injected CSS, CSS variables, colour tokens (light/dark), springs, motion, neutral adaptation, hue inventory |
| `references/file-manifest.md` | Every kit file with size, git blob id, dependencies, role; registry commands; pinned raw URLs |
| `references/docs-full.md` | All docs pages verbatim with the exact source of every live demo |
| `references/layout.md` | Building a whole screen with glass controls |

Components covered: GlassButton, GlassActionButton, GlassTabs, GlassBadge, GlassSlideToConfirm, GlassCard, RangeSlider, Switch, Checkbox, GlassSelect, GlassButtonGroup, GlassDropdownMenu, GlassPopover, GlassMenu, GlassSearch, GlassInput, GlassDialog, GlassAccordion, GlassToaster, GlassDateReel, GlassCarousel (held back upstream), sweepPage — plus the building blocks GlassLayer, GlassLens, GlassPopup (Anchor / Surface / Text / useGlassPopup), GlassCounter, gather, wave, dom-snapshot and the controls' renderer.

## Use it

**Cursor** — copy this repo's folder into your project (or user) skills folder:

```bash
mkdir -p .cursor/skills/liquid-glass-ui-ux
cp -r SKILL.md references .cursor/skills/liquid-glass-ui-ux/
```

Then ask: *"Build this screen with the Liquid Glass design system"*. The agent reads `SKILL.md`, installs the real kit files and follows the rules.

**Grok Bot** — save the content of `SKILL.md` as a skill (name `Liquid Glass UI/UX`) and keep `references/` available next to it, or point the bot at this repository.

**Any agent** — `npx skills add <owner>/liquid-glass-ui-skill` where the tool supports GitHub skill repos.

> The frontmatter `name` is `Liquid Glass UI/UX`. Some tools expect a lowercase folder-style name; if yours rejects the slash, use `liquid-glass-ui-ux` as the name and keep everything else unchanged.

## Rules the skill enforces

1. Follow only what the design system contains; ask before anything outside it.
2. Install the kit files verbatim (shadcn CLI or pinned commit); never edit or re-implement the engine.
3. Strictly neutral palette (white, black, greys): the kit's default blue and any demo colour are overridden only through documented props, never by editing files.
4. One component per verb; glass on controls only; one height per row.

## Licence

The skill text is derived from MIT-licensed material of bilalgursen/liquid-glass (© 2026 Bilal Abdullah Gürşen); that licence applies to the quoted code and docs. Upstream: https://github.com/bilalgursen/liquid-glass/blob/eb79ea775ff7f099145a2731c4468dc756337fbf/LICENSE
