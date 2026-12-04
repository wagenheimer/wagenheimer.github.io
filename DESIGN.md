---
name: Cezar's MSX workshop
description: Each project is a cartridge, each page its label and booklet, laid on the MSX SCREEN 0 blue.
colors:
  screen-blue: "#5955e0"
  screen-deep: "#3c38b4"
  screen-line: "#8f8cf2"
  on-screen: "#ffffff"
  on-screen-soft: "#f3f2ff"
  plastic: "#24242a"
  plastic-rib: "#34343c"
  label-stock: "#f6f5f0"
  ink: "#15151b"
  ink-soft: "#4a4a57"
  label-rule: "#c9c8c0"
  action-red: "#b4554a"
  action-red-deep: "#94443b"
  band-yellow: "#e6ce80"
  band-green: "#3fbf5a"
  band-cyan: "#42ebf5"
  focus-yellow: "#ffe55c"
  slot-mouth: "#17154f"
  frame-black: "#000000"
  code-night: "#0e0f3d"
typography:
  display:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(2.9rem, 7.4vw, 5.6rem)"
    fontWeight: 800
    lineHeight: 0.92
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(2.1rem, 4.6vw, 3.3rem)"
    fontWeight: 800
    lineHeight: 0.98
  title:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1.45rem"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "0.01em"
  body:
    fontFamily: "Barlow, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.65
  lede:
    fontFamily: "Barlow, system-ui, sans-serif"
    fontSize: "clamp(1.15rem, 1.9vw, 1.35rem)"
    fontWeight: 400
    lineHeight: 1.55
  action:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1.35rem"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "0.02em"
  label-caps:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1rem"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "0.05em"
  pixel:
    fontFamily: "Silkscreen, Barlow Condensed, monospace"
    fontSize: "0.72rem"
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: "0.02em"
  code:
    fontFamily: "Cascadia Code, Consolas, Courier New, monospace"
    fontSize: "0.92rem"
    fontWeight: 400
    lineHeight: 1.6
rounded:
  none: "0px"
spacing:
  hairline: "1px"
  frame: "8px"
  label-inset: "1rem"
  gutter: "2rem"
  section: "clamp(4.5rem, 9vw, 7.5rem)"
  container: "1120px"
components:
  button-primary:
    backgroundColor: "{colors.action-red}"
    textColor: "{colors.on-screen}"
    typography: "{typography.action}"
    rounded: "{rounded.none}"
    padding: ".85rem 1.4rem .8rem"
  button-primary-hover:
    backgroundColor: "{colors.action-red-deep}"
    textColor: "{colors.on-screen}"
  button-quiet:
    textColor: "{colors.on-screen}"
    typography: "{typography.label-caps}"
    padding: ".85rem .2rem"
  cartridge:
    backgroundColor: "{colors.plastic}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  cartridge-label:
    backgroundColor: "{colors.label-stock}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  label-foot:
    backgroundColor: "{colors.action-red}"
    textColor: "{colors.on-screen}"
    padding: ".7rem 1rem"
  label-foot-hero:
    backgroundColor: "{colors.action-red}"
    textColor: "{colors.on-screen}"
    typography: "{typography.action}"
    padding: ".95rem clamp(1rem, 3vw, 2rem)"
  label-foot-hero-hover:
    backgroundColor: "{colors.action-red-deep}"
  shelf-slot:
    backgroundColor: "{colors.screen-deep}"
    height: "64px"
  note:
    backgroundColor: "{colors.label-stock}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "clamp(1.4rem, 3vw, 2.4rem)"
  download-tile:
    backgroundColor: "{colors.label-stock}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: ".9rem 1rem 1rem"
  top-bar:
    backgroundColor: "{colors.screen-deep}"
    textColor: "{colors.on-screen-soft}"
    height: "3.5rem"
  lang-switch-current:
    backgroundColor: "{colors.on-screen}"
    textColor: "{colors.screen-deep}"
    typography: "{typography.pixel}"
  screen-frame:
    backgroundColor: "{colors.frame-black}"
    padding: "{spacing.frame}"
---

# Design System: Cezar's MSX workshop

> **One stylesheet, four sites.** `styles.css` in this repository is the single source of the system and is copied verbatim into the three project sites: `kings-valley-2/site/styles.css` (local: `E:/GreenSauceGames/KingsValley2-OpenSource/site`), `kings-valley-1/site/styles.css` (local: `E:/GreenSauceGames/KingsValley1-Remake/site`) and `MsxAudio/site/styles.css` (local: `K:/Games/Open Source/MsxAudio/site`). Any change here must be copied to all three, byte for byte; the four files were identical when this document was written. The fonts under `assets/fonts/` travel with it.

## Overview

**Creative North Star: "The Cartridge on SCREEN 0"**

Each project is a cartridge, and each page is that cartridge's label and booklet, laid on the TMS9918 SCREEN 0 blue (colour 4, light blue) the audience learned to read on. The ground is drenched in that blue from edge to edge; the objects on it are charcoal ribbed-plastic cartridges carrying white label stock, a coloured band across the top of each label, and a TMS dark-red action band at the foot. On the hub they stand seated in a slot and rise out of it when pointed at. Everything that is not a cartridge (spec rows, ledgers, FAQ, steps) is printed straight onto the blue as booklet pages, ruled with one-pixel hairlines.

The register is warm and personal, not a spec sheet: big condensed heavy-italic display lines carry Cezar's voice, a plain humanist body does the reading, and a tiny pixel face appears only where a real cartridge label would print catalog data (machine, year, size, step numbers, the language switch). Corners are square everywhere. Screenshots always sit inside a thick black MSX border frame, so the pixel art reads as a screen rather than as decoration.

This world replaced an earlier dark, GitHub-like look; nothing from that system carries over.

**Key Characteristics:**
- Drenched SCREEN 0 blue ground (TMS9918 colour 4); deeper border-blue for the top bar, footer and the shelf slot.
- Cartridges: charcoal plastic with a ribbed top edge and a notch, white label stock inside.
- One coloured band per project (yellow King's Valley II, green King's Valley I, cyan MSXScope); TMS dark red is the action band, on the hub shelf and on every project hero.
- Square corners, one-pixel hairline rules, soft deep drop shadows only under physical objects.
- Condensed heavy italic for display, plain Barlow body, Silkscreen pixel caps only for catalog data.
- Screenshots framed in black at 8px, pixel art rendered `pixelated`.

## Colors

A TMS9918-derived palette: the colour-4 light blue ground, charcoal plastic, cream label stock and the MSX colour bands.

### Primary
- **SCREEN 0 Blue** (screen-blue): TMS9918 colour 4, the page ground on every surface. White text on it measures 5.5:1 and Pale Lavender 5.0:1, so body text on the blue stays White or Pale Lavender and nothing dimmer.
- **TMS Dark Red** (action-red): the primary action and only that: the foot band of every cartridge label (hub shelf and project heroes), the `act` button, the top band of download tiles. White on it is 4.8:1; it deepens to **Pressed Red** (action-red-deep, 6.7:1) on hover.

### Secondary
- **Project Bands**: **Label Yellow** (band-yellow) for King's Valley II and the hub default, **Phosphor Green** (band-green) for King's Valley I, **SCC Cyan** (band-cyan) for MSXScope. Each appears as the 14px top band of a label or note and as the stripe on the brand cartridge glyph, set through the `--band` variable by `cart--kv1 / --kv2 / --scope` and by the body classes `p-kv1 / p-kv2 / p-scope`.

### Tertiary
- **Cursor Yellow** (focus-yellow): focus outlines (3px, offset 3px), text selection and the skip link (4.4:1 against the ground, above the 3:1 non-text floor). Never decorative.

### Neutral
- **Border Blue** (screen-deep): top bar, footer, the cartridge notch, the shelf slot. **Slot Mouth** (slot-mouth): the dark 8px opening line inside the slot.
- **Hairline Blue** (screen-line): every rule on the blue (section tops, spec rows, ledger, FAQ, bar and footer edges, slot lip). Rules only (1.9:1); never text, never an outline.
- **White** (on-screen) and **Pale Lavender** (on-screen-soft): primary and secondary text on blue (secondary text is set at weight 400 and must not get dimmer than this).
- **Charcoal Plastic** (plastic) and **Rib** (plastic-rib): cartridge bodies and their ribbed top strip.
- **Label Stock** (label-stock), **Ink** (ink), **Soft Ink** (ink-soft), **Label Rule** (label-rule): everything printed on a label, note or download tile.
- **Frame Black** (frame-black): screenshot, video and step-image frames. **Code Night** (code-night): `pre` blocks, with a hairline-blue border.

### Named Rules
**The One Red Rule.** Red marks the thing you do next: the download, the play band, the share-a-memory button. It is never a heading colour, an accent or a status.

**The Band Identifies Rule.** A project's band colour says which cartridge you are holding; it is not an action colour and never carries text.

## Typography

**Display Font:** Barlow Condensed 800 italic (with Arial Narrow)
**Body Font:** Barlow 400/600 (with system-ui)
**Label/Mono Font:** Silkscreen 400 for catalog data; Cascadia Code (with Consolas) for code

**Character:** A packaging-style condensed italic that shouts like a 1980s box title, against a calm humanist body that reads like the booklet. The pixel face is the cartridge's fine print.

### Hierarchy
- **Display** (800 italic, clamp(2.9rem, 7.4vw, 5.6rem), 0.92): the hub's personal H1 and the 404 line. On project pages the H1 is the hero label title (clamp(2.8rem, 7vw, 5.4rem)).
- **Headline** (800 italic, clamp(2.1rem, 4.6vw, 3.3rem), 0.98): section H2s; label titles on the shelf at clamp(1.9rem, 3.6vw, 2.5rem); ledger numbers with tabular figures.
- **Title** (600, 1.3 to 1.45rem, 1.15 to 1.25): H3, spec terms, FAQ questions.
- **Label caps** (600, uppercase, 0.05 to 0.06em tracking): status lines, hero subtitles, nav links, the quiet link.
- **Body** (400, 1.125rem, 1.65): reading text, capped at 62 to 70ch. **Lede** (clamp(1.15rem, 1.9vw, 1.35rem), 1.55, max 62ch) opens a page.
- **Pixel** (Silkscreen 400, 0.72 to 0.8rem): label rows, step numbers, the language switch, download file details, the `> ` status prompt.

### Named Rules
**The Fine Print Rule.** Silkscreen prints catalog data only: machine, year, format, sizes, counters. It never sets a sentence, a heading or a label above a heading.

**The Printed Status Rule.** Status is a line of label text after a `> ` prompt, in uppercase condensed caps, never a pill or badge.

## Layout

A single centred column, `min(1120px, 100% - 2.5rem)`, with reading blocks capped near 62 to 70ch. Sections stack at the `section` rhythm (clamp(4.5rem, 9vw, 7.5rem)) and each opens with a one-pixel hairline-blue rule and 2.25rem above its heading; `section--flush` drops the rule for content that continues the hero.

The hub's first viewport is the personal H1 and lede, then the **shelf**: three cartridges in a three-column grid. Above 900px they stand seated in a 64px border-blue slot that runs past the column by 1rem each side, with 84px of plastic hidden below the label inside it. Project pages open with one wide **hero cartridge** holding the H1, subtitle, status, the red action band and the framed screenshot. Below it, booklet sections: the note, video, spec rows, screens grid (2 or 3 columns), ledger, steps, downloads, FAQ.

Breakpoints: at 900px and below the shelf becomes one column (max 34rem, slot hidden) and split, memory and spec grids collapse; at 700px screenshot grids go to one column; at 560px body drops to 1.05rem, display to 2.55rem, the hero label title to 2.6rem, and the top bar becomes brand plus EN/PT on one row with the nav on a second, horizontally scrolling row.

## Elevation & Depth

Flat colour on a flat ground, with physical objects lifted. Only things that exist as objects (cartridges, notes, download tiles, screenshot frames, the ledge, the primary button) cast a soft, deep, negatively spread shadow below them; booklet content printed on the blue has none. Lift is the interaction: a seated cartridge rises 72px out of the slot (18px when the shelf is stacked), a download tile rises 4px, the button 2px.

### Shadow Vocabulary
- **Cartridge** (`box-shadow: 0 1px 0 #44444e inset, 0 22px 40px -22px rgba(0,0,0,.75)`): resting cartridges; the inset line catches light on the plastic top.
- **Cartridge pulled** (`0 1px 0 #44444e inset, 0 40px 50px -24px rgba(0,0,0,.85)`): a shelf cartridge on hover or focus-within.
- **Slot** (`0 -10px 24px -14px rgba(0,0,0,.55), 0 24px 30px -20px rgba(0,0,0,.6)`): the shelf slot, shading the plastic that enters it.
- **Label sheet** (`0 22px 40px -24px rgba(0,0,0,.7)`): the note.
- **Screen** (`0 20px 36px -22px rgba(0,0,0,.8)`): framed screenshots.
- **Tile** (`0 16px 28px -18px rgba(0,0,0,.8)`): download tiles.
- **Ledge** (`0 18px 30px -18px rgba(0,0,0,.6)`): the stacked-shelf ledge below 901px is hidden; this value survives only in the base rule.

### Named Rules
**The Objects Cast Shadows Rule.** If it would not exist as a physical thing in the box (a cartridge, a printed sheet, a monitor, the slot), it sits flat on the blue. The `act` button is printed, not an object, and has no shadow.

## Shapes

No radius anywhere: every surface, button, frame and switch is square (0px). Form comes from the cartridge silhouette: a ribbed 30px top strip of 3px ribs every 11px, a centred notch 22% wide and 8px deep cut in border blue, a 14px colour band across the label top (10px on download tiles). Rules are one pixel; the only thick lines are the 3px top rule on steps, the 6 to 8px black screenshot frames and the 3px focus outline. The FAQ toggle is a drawn plus made of two 2px bars, not a glyph.

## Components

### Buttons
Heavy and printed, like the box's call to action.
- **Shape:** square (0px).
- **Primary on a cartridge (hero band):** on project heroes the action is the label's red foot band itself (`label-foot--hero`): a full-width TMS Dark Red strip with the download link in condensed 800 italic uppercase (clamp(1.3rem, 2.4vw, 1.6rem)) and an inline SVG arrow on the left, the source link underlined on the right. Each half darkens to Pressed Red on hover.
- **Primary off a cartridge (`act`):** TMS Dark Red, white Barlow Condensed 800 italic uppercase at 1.35rem, padding .85rem 1.4rem .8rem, optional 1.05em inline SVG icon, no shadow. Used where no label exists (the note's share-a-memory, the 404).
- **Hover / Focus:** deepens to Pressed Red and lifts 2px over .25s with the house ease `cubic-bezier(.16, 1, .3, 1)`; focus is the 3px Cursor Yellow outline. Reduced motion removes the transition.
- **Quiet:** condensed 600 uppercase text with a .3em-offset underline, no box; the secondary action beside a primary `act`.

### Cartridge (signature)
The world's carrier, used on the hub shelf and as each project's hero.
- **Body:** Charcoal Plastic with the ribbed top strip and notch; cartridge shadow.
- **Label:** Label Stock with the 14px project band; inside, in order: a pixel label row (machine or format left in Ink; publisher, year and ROM size such as "Konami 1988 · 128 KiB" right in Soft Ink) over a Label Rule hairline, the condensed italic title, the framed screenshot, a short text, the `> ` status line, and (on the shelf) the red foot band naming the action plus a Source link.
- **Shelf behaviour:** the whole cartridge is one link (the title link's `::after` covers it). Above 900px it stands in the slot with 84px of plastic below the label; hover or focus-within raises it 72px over .45s, half out of the slot. Stacked, the lift is 18px. The Source link sits above the overlay.
- **Hero variant:** spans the column, title at display scale, uppercase subtitle, status line, then the red hero foot band carrying Download and Read the source, then the screenshot (capped at min(72vh, 640px), shown whole).

### Note
The personal letter, printed on label stock: Label Stock, Ink text at 1.15rem, the project band on top, max 52rem, signed with "Cezar" in condensed italic. It carries the one "why I made it" or "share a memory" message per page.

### Download tiles
Three small label sheets in an auto-fit grid (min 230px): red 10px top band, platform name in condensed italic 1.8rem, pixel file details below. Hover lifts 4px.

### Booklet patterns on the blue
- **Spec rows:** a definition list ruled in hairline blue; term in condensed 600 at 1.3rem (column 10 to 17rem), description in Pale Lavender with key phrases in White.
- **Ledger:** numbers kept as evidence (measured counts, as on King's Valley I); auto-fit cells with heavy italic tabular figures over a Pale Lavender caption, hairline-ruled. Feature lists and product facts go in spec rows instead, as MSXScope does.
- **Steps:** an ordered list in auto-fit columns, each topped by a 3px White rule and a pixel counter.
- **Screens:** screenshots in an 8px black frame with Pale Lavender captions; grids of 2 or 3.
- **Video:** 16:9 privacy-mode embed in the same black frame.
- **FAQ:** `details` rows ruled in hairline blue, condensed 600 questions, a drawn plus that rotates to a minus.
- **Code:** `pre` on Code Night with a hairline-blue border.

### Navigation
Slim Border Blue top bar (min 3.5rem) with a bottom hairline. The brand is a tiny drawn cartridge glyph (band colour per project) beside the name in condensed italic. Nav links are condensed 600 uppercase in Pale Lavender, turning White and underlined on hover. On phones (560px and below) brand and language share the first row and the nav scrolls sideways on a second row without wrapping. The language switch is a hairline-boxed pair in Silkscreen; the current language is inverted (White ground, Border Blue text). The footer repeats Border Blue with the name, links and the Konami notice.

## Do's and Don'ts

### Do:
- **Do** keep the SCREEN 0 Blue ground on every page and Border Blue for the bar, footer and the shelf slot.
- **Do** put every project on a cartridge: plastic body, label stock, its band colour on top.
- **Do** reserve TMS Dark Red for the single next action on a surface; on a cartridge that action is the label's red foot band, not a floating button.
- **Do** frame every screenshot and video in black (6 to 8px) and render pixel art with `image-rendering: pixelated`.
- **Do** keep all corners square and all rules one pixel.
- **Do** write status as a printed `> ` label line in condensed caps.
- **Do** copy `styles.css` to the three project sites whenever it changes, and keep the files identical.
- **Do** respect `prefers-reduced-motion`: lifts and transitions switch off.

### Don't:
- **Don't** round a corner or add a pill, badge or chip.
- **Don't** use red for anything that is not an action, or a band colour for text.
- **Don't** set sentences, headings or labels above headings in Silkscreen.
- **Don't** add shadows to content printed on the blue; only objects cast them.
- **Don't** return to the dark, neon or GitHub-like retro landing this world replaced.
