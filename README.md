# Ekinoxis brand

The single source for the Ekinoxis brand: colors, type, corners, logos, fonts and imagery.
Every other copy (Figma, the claude.ai design system, each repo's `DESIGN.md`, `marketing/design-system`) is downstream of this repo. If a copy disagrees with this repo, the copy is wrong.

**Idea.** Ekinoxis comes from the equinox, the moment light and dark are equal. The brand is a near-black ground with one line of Equinox Cyan light running through it.

## Install

```bash
npm i github:Ekinoxis-evm/brand          # latest
npm i github:Ekinoxis-evm/brand#v0.1.8   # pinned (recommended)
```

```js
// Tailwind 3: tailwind.config.js
module.exports = { presets: [require('@ekinoxis/brand/tailwind')], /* … */ };
```

```css
/* Plain CSS: CSS variables (--ekx-color-obsidian…) and type classes (.ekx-type-display…) */
@import '@ekinoxis/brand/tokens.css';
@import '@ekinoxis/brand/fonts.css';
```

```js
// JS (Remotion, scripts): a flat token object
import brand from '@ekinoxis/brand';
brand['color-equinox-cyan']; // '#8ff5ff'
```

Logos, social avatars, fonts and imagery are available at `@ekinoxis/brand/logos/…`, `/social/…`, `/fonts/…` and `/imagery/{message,scene,mood}/…` (with `imagery/higgsfield.json` listing each Higgsfield image and its prompt). The package ships TypeScript types: the default export is typed with every token name.

## Change a token

1. Edit `tokens.json`. It uses the W3C Design Tokens format.
2. Run `npm run build`. This regenerates `dist/` and fails if a text color drops below 4.5:1.
3. Commit, tag (`v0.x.y`) and push. Update the matching variable in the Figma file [Ekinoxis Brand](https://www.figma.com/design/HpSpJntFKFAHG1AEZS4my4) (collection "Brand"). After a color change, also run `npm run logos`.
4. Projects bump their pinned tag.

## Color

Dark only. Black is the canvas, and cyan is the one light.

| Token | Hex | Use |
|---|---|---|
| void | `#000000` | Canvas, lowest surface |
| obsidian | `#0a0a0a` | Page background |
| deep-tide | `#111111` | Cards |
| tide | `#171717` | Containers, card hover |
| raised-tide | `#1c1c1c` | Inputs |
| high-tide | `#242424` | Highest container |
| bright-tide | `#2a2a2a` | Brightest surface |
| first-light | `#ededed` | Main text (16.9:1) |
| mist | `#a3a3a3` | Secondary text (7.9:1) |
| slate-label | `#8f8f8f` | Labels. The dimmest color allowed for text (6.1:1) |
| hairline | `#3d3d3d` | 1px dividers. Never text |
| logo-ring | `#707070` | Logo ring only. Never text (4.2:1) |
| equinox-cyan | `#8ff5ff` | The one accent |
| equinox-cyan-deep | `#00deec` | Hover / pressed |
| equinox-cyan-on-light | `#00789e` | Logo on light backgrounds only |
| ink-on-cyan | `#005d63` | Text on cyan (6.1:1) |
| cosmic-blue | `#9492ff` | Secondary accent |
| signal-green | `#00ff41` | Matrix green. End states only: done, live, the goal |
| alert-coral | `#ff716c` | Errors, and the low step of a scale |
| signal-amber | `#ffd45c` | Warnings, and the middle step of a scale |
| chart-1…4 | `#c47524` `#0f98a6` `#7a9700` `#5585ff` | Charts |

Contrast ratios are measured on obsidian.

**Rules**
- **One light.** Each screen, slide or frame has one cyan focal point. If two things glow, one of them is wrong.
- **Full-strength text.** Never fade text with opacity. Use mist or slate-label at full strength.
- **Green means arrival.** Signal green marks an end state. It is never decoration. (`signal-lime` is a deprecated alias for it, and will be removed in v0.2.)
- **Status colors are signals, not accents.** Coral, amber and green only mean bad / good / excellent (or error / warning / done). Rating scales run coral → amber → green, like a traffic light. Always pair the color with a word, never color alone.

## Type

Three faces, each with one job. All are OFL-licensed and bundled in `fonts/`: woff2 for the web, plus static Space Grotesk TTFs in `fonts/static/` for Figma, desktop apps and the logo script.

| Face | Job |
|---|---|
| Space Grotesk 700 (300 for the wordmark's brackets) | Headlines, wordmark, buttons |
| Inter 400 | Body. Never 300 on black, because it blooms |
| Space Mono 400 | Labels, metadata, figures |

Scale: display `clamp(3rem, 9vw, 8rem)` / 0.9 / −0.05em · headline `clamp(1.875rem, 4vw, 3rem)` · title 1.5rem · body 1.125rem / 1.625 · label 12px mono +0.1em uppercase · label-sm 11px.
Nothing is smaller than 11px, and 11px is for badges only.

## Corners

**Square everywhere: 0px.** This covers web, reels, video covers, slides and print. `radius-full` is only for things that are circles by nature, such as avatars and status dots.

## Logo

The mark is a solid half-disc inside a thin ring, split by a vertical axis: light and dark in balance. The lockup is mark + `[ EKINOXIS ]`, with the brackets in cyan at weight 300.

Every logo comes in five tones, and each one ships as both an SVG and a PNG: `logos/{mark,horizontal,stacked,wordmark}/{svg,png}/ekinoxis-<family>-<tone>`.

| Tone | Use on | Colors |
|---|---|---|
| `cyan-on-black` | Anywhere (has its own black background) | ring `hairline`, disc and brackets cyan, type `first-light` |
| `cyan-transparent` | Dark backgrounds | same, no background |
| `cyan-on-light` | Light backgrounds | ring `logo-ring`, disc and brackets `equinox-cyan-on-light`, type black |
| `white` | Dark backgrounds, one color | ring `logo-ring`, everything else `first-light` |
| `black` | Light backgrounds, one color | ring `logo-ring`, everything else black |

- The text is converted to outlines, so the SVGs render the same everywhere with no font installed.
- The axis is a real gap, not a black line, so the mark works on any background.
- PNGs render the mark 512px tall.
- Every file includes clear space of a quarter of the mark's height. Don't recolor, stretch, outline or add effects.

**Social avatars.** `social/ekinoxis-avatar` (mark) and `social/ekinoxis-avatar-with-wordmark` (stacked) are 1024px squares on black, in SVG and PNG, for profile pictures.

**Regenerate.** All the logo and avatar files come from one script, `scripts/logos.mjs`, which uses the geometry of ekinoxis.xyz's `BrandLogo.tsx` and the colors in `tokens.json`. After a color change, run `npm i && npm run logos` (macOS with Chrome installed). Never edit a logo file by hand.

## Imagery

Three jobs, never mixed:

- **Message: one object that carries the point** (`imagery/message/`). Cyan-lit objects on near-black, half in shadow, lit from one side: a vault, a key, a chip, a maze with one lit path. Use them for blocks that make a point.
- **Scene: the place or the person, as context** (`imagery/scene/`). Data centers, the Earth at night, a trader seen from behind, a classroom at night. People only from behind or in silhouette, never a recognizable face.
- **Mood: atmosphere only** (`imagery/mood/`: `metal`, `fog`, `horizon`, `horizon.mp4`, `glow`, `rays`, `waves`). Behind a hero or a section. They never carry a message.

Every image follows the same rules: a dark half and a lit half, one teal-cyan light, desaturated, and no text, logos or faces. Never use the same image twice on one page or in one video.

**Don't.** Generic backgrounds of glowing dots joined by lines, dotted decorative lines, glowing "hologram" padlocks used as filler, warm or full-color stock photos.

### Making new images (Higgsfield)

Images are made on our Higgsfield Plus plan. Every Higgsfield image in this repo is listed in `imagery/higgsfield.json` with its model, date, Higgsfield id and the exact prompt, so it can be remade or varied.

- **Model:** GPT Image 2.6. 5:4 for web sections and reel panels, 4:5 for Instagram feed posts and carousels, 9:16 for stories and reel covers.
- **Where they go:** web sections and heroes, the top panel of reels, and Instagram information posts and carousels (one image per slide, text in the dark half, never over the lit object).
- **Higgsfield project:** every image here also lives in the Higgsfield project "Ekinoxis brand", in the folders `message`, `scene` and `mood`, at full size.
- **Base prompt:** "Cinematic low-key photograph of <one object or place>, single thin teal-cyan light from one side, deep black background, desaturated, shallow depth of field, film grain, <lens>. No text, no logos." For mood images: "Pure atmosphere background, deep black with <soft teal light: glow, rays, waves>…, no objects, no text."
- **Quality:** generate on higgsfield.ai with the plan's Unlimited button (Medium quality, 2K: 2240×1792 at 5:4). Through the MCP each image costs credits and comes out at 1120×896, too small for a full-screen hero. Every image in this repo is 2K (`source_size` in the index).
- **Add one:** export webp, at most 2240px on the long side, quality 80, into the right job folder, and add its entry to `imagery/higgsfield.json`. Video: Seedance, from one of these stills as the first frame, 5 s, silent, nearly still camera, no cuts, no particles or flares.

## Icons and third-party logos

- **Icons:** Phosphor only, in the duotone style: a cyan line with a 20% cyan fill. Never mix icon sets, never draw icons by hand, never use emoji as icons.
- **Other brands' logos** (a partner, an exchange, an AI model): always the official logo in its own colors, never recolored, never a monochrome icon set version, never cut out by hand. Dark-ink logos use their white version.
- **Glass tiles:** a logo or icon sits on a dark glass tile: translucent dark fill with a backdrop blur, a faint highlight at the top, a 1px `hairline` border, two cyan corner ticks (top-left and bottom-right) and a soft shadow. Square corners, like everything else. Wordmarks get wide tiles. Never a flat white or light chip.

## Voice

The same in Spanish and English.

- **Talk to the reader directly.** Use *tú* in Spanish and "you" in English: "Tus llaves, tu dinero" / "Your keys, your money". Never use *usted*, and never write in an impersonal voice ("Llaves propias.").
- **Sentence case.** Headlines, buttons and titles start with a capital and continue in lowercase: "Aprende a custodiar tus criptos".
- **ALL CAPS only for the few giant display lines** (the hero slogan, a cover title) and for mono labels and badges. Never for running headlines or paragraphs.
- **Plain words first.** A headline says what the reader gets. The technical term goes in a label or subtitle underneath.

## Copies and their status

| Copy | Status |
|---|---|
| `company/ekinoxisweb` | On this package (v0.1.6), live. Bump to v0.1.8 to get the 2K imagery |
| `company/ekinoxisweb/public/brand/` | Synced from this package by `npm run brand:sync` |
| `marketing` (`remotion/`, `produccion/ads/`, `DESIGN.md`) | On this package (v0.1.8) since 25 Nov: colors and corners come from here. `marketing/DESIGN.md` keeps only marketing rules (reels, covers, captions). `marketing/design-system/` is the old blue kit, kept as history |
| `company/design-system` | Stale (blue, 25 Aug, no git). Retire |
| claude.ai design system `Cwh4Z8bwcXScrE91H4rtT3` | Tokens synced to v0.1.5 (v0.1.6 and v0.1.7 change no tokens). Imagery from v0.1.7+ not added yet |
| Figma [Ekinoxis Brand](https://www.figma.com/design/HpSpJntFKFAHG1AEZS4my4) | Tokens synced to v0.1.5 (variables, text styles, 20 logo components). Imagery from v0.1.7+ not added yet |
