# Honesty Box - Component Reference Detail

This file supplements CLAUDE.md with implementation detail so Claude doesn't need to re-read source files each session. It covers design tokens, established class names, and the canonical HTML patterns for every component type.

---

## CSS Files & Responsibility

| File | Owns |
|---|---|
| `styles/styles.css` | Reset, tokens (variables), typography, buttons, icons, chips, utility classes, layout primitives (`header`, `main`, `nav`, `.answer-arena`) |
| `styles/input-styles.css` | Page layout (`.page`, `.content-wrapper`, `.content`), question styles, form inputs, grid buttons, validation messages |
| `styles/love-button-styles.css` | Love button component - page layout overrides, circle, rings, fill, adjustment buttons |
| `styles/tinderland-styles.css` | Tinderland card (variants + swipe states) and the swipe-specific Tosser furniture |
| `styles/bingo-styles.css` | Bingo - 3 × 3 board, drop zones, draggable card |
| `styles/dropper-styles.css` | Dropper and Dragger - header strip, card, horizontal and vertical drop zones |
| `styles/ai-styles.css` | AI conversation - chat dock, input, message thread, platform avatar |
| `styles/insert-word-styles.css` | Insert Word - inline trigger, word menu |
| `styles/expand-image-styles.css` | Expand Image - thumbnail, expand button, lightbox |
| `styles/pie-styles.css` | Pie - slices, dividers |
| `styles/bubble-styles.css` | Bubble - bubble field, bubble buttons |
| `styles/switch-nav-styles.css` | Switch Nav - grey track, switch buttons (icon + text, icon only) |
| `styles/type-styles.css` | Trial text styles from the Figma "Text Style Updates" frame: `.type-question-lg`, `.type-question-md`, `.type-label`, `.type-text-rg`. Linked by `inputs-type-styles.html`, and by `index.html` as a proposed update |

---

## Design Tokens Quick Reference

All tokens live in `:root` in `styles.css`.

### Brand Colours (most-used)

```
--blu-00   #f3f8ff  (page background, surface-brand-muted)
--blu-10   #cfe4ff
--blu-20   #9fc9ff  (surface-brand-subtle)
--blu-50   #0f77ff  (PRIMARY brand - buttons, text-brand-strong, question text)
--blu-60   #005ed8  (hover state)
--blu-70   #0046a2  (active state)
```

### Semantic Surface Tokens

```
--surface-primary          white
--surface-secondary        --grey-1  (#f7f7f7)   ← input backgrounds, secondary buttons
--surface-tertiary         --grey-2  (#dbdbdb)
--surface-disabled         --grey-2
--surface-brand-strong     --blu-50
--surface-brand-muted      --blu-00
--surface-brand-subtle     --blu-20
--surface-error-strong     --red-50
--surface-error-muted      --red-00
```

### Semantic Text Tokens

```
--text-primary             --grey-9  (#1b1b1b)
--text-secondary           --grey-7
--text-tertiary            --grey-5
--text-disabled            --grey-3
--text-primary-inverted    --grey-1  (white-ish - on dark backgrounds)
--text-brand-strong        --blu-50
--text-error-strong        --red-50
```

### Semantic Border Tokens

```
--border-primary           --grey-2
--border-secondary         --grey-3
--border-highlighted       --grey-8
--border-highlighted-brand --blu-50  ← focus rings, selected state
```

### Size Scale (rem)

```
--size-4   0.25rem    --size-8   0.5rem     --size-12  0.75rem
--size-16  1rem       --size-20  1.25rem    --size-24  1.5rem
--size-28  1.75rem    --size-32  2rem       --size-36  2.25rem
--size-40  2.5rem     --size-48  3rem       --size-56  3.5rem
--size-64  4rem       --size-72  4.5rem     --size-80  5rem
--size-96  6rem
```

### Shadows

```
--shadow-card          0 4px 12px rgba(0,0,0,0.1)   draggable card at rest
--shadow-card-lifted   0 4px 12px rgba(0,0,0,0.2)   hovered or grabbed
--shadow-menu          0 2px 4px rgba(0,0,0,0.05)   pop-up menus with a caret
```

Offset, blur and colour only, so a token works in `filter: drop-shadow(var(--…))`
and `box-shadow: var(--…)`. Cards: Tinderland, Bingo, Dropper. Menu: Don't Know,
Insert Word.

### Radius Scale

```
--radius-xs  --size-4    --radius-s   --size-8
--radius-m   --size-12   --radius-l   --size-16
--radius-xl  --size-20   --radius-wrap --size-24  (main card corners)
```

### Layout Spacing

```
--site-header-padding-y    8px at ≤900px tall → 16px at ≥1100px (dvh, same range as the bottom nav); fixed 8px at ≤1024px wide
--site-header-logo-height  --size-32  (logo slot; the logo is capped at this height)
--nav-top-height        calculated - 2 × header padding + logo slot (48px → 64px)
--nav-bottom-height     calculated - follows the bottom nav's rendered height
--space-inline-main     --padding-inline-lg  (16px at 375px wide → 24px at 960px)
--space-block-main      --padding-block-lg   (16px at 700px tall → 24px at 1100px)
```

### Fluid Inline Padding

General-purpose horizontal spacing. Each value grows with the viewport width between
375px and 960px (the stage max width) and is fixed outside that range. Written in
`rem` + `vw` so it follows the browser's text size and zoom. Drives
`--space-inline-main` and `.content-wrapper`.

```
--padding-inline-xxs   2px → 4px
--padding-inline-xs    4px → 8px
--padding-inline-sm    8px → 12px
--padding-inline-rg   12px → 16px
--padding-inline-lg   16px → 24px
--padding-inline-xl   24px → 32px
```

### Fluid Block Padding

The vertical partner to the inline scale, same steps. Each value grows with the
viewport height (`dvh`) between 700px and 1100px tall and is fixed outside that range.
Drives `--space-block-main`, `.content-wrapper` and the heading gaps.

```
--padding-block-xxs    2px → 4px
--padding-block-xs     4px → 8px
--padding-block-sm     8px → 12px
--padding-block-rg    12px → 16px
--padding-block-lg    16px → 24px
--padding-block-xl    24px → 32px
```

### Fluid Gaps

Flexbox `gap` values on the same steps as the padding scales, which they alias.
Pick the axis by the flex direction: `--gap-inline-*` for items in a row (grows with
width, 375px → 960px), `--gap-block-*` for items stacked in a column (grows with
height, 700px → 1100px tall), so vertical gaps tighten on short screens with the padding.

```
--gap-inline-xxs / --gap-block-xxs    2px → 4px
--gap-inline-xs  / --gap-block-xs     4px → 8px
--gap-inline-sm  / --gap-block-sm     8px → 12px
--gap-inline-rg  / --gap-block-rg    12px → 16px
--gap-inline-lg  / --gap-block-lg    16px → 24px
--gap-inline-xl  / --gap-block-xl    24px → 32px
```

Existing components still use fixed `--size-*` gaps; these are for new work and
for converting gaps that should flex with the screen.

### Control Heights (styles.css)

The rendered height of each `.btn` size, so a text input matches the button beside
it exactly. The buttons set no height of their own (text plus padding); each token
repeats that sum - button font size × 1.15 (normalize.css `<button>` line-height) +
8px padding top and bottom - so it follows the fluid font sizes. Change a token if
the button's font size, line-height or padding changes.

```
--control-height-sm   --p-size-small × 1.15 + 16px     30px → 32px   .btn-sm → .text-input--sm
--control-height-md   --p-size-regular × 1.15 + 16px   32px → 34px   .btn    → .text-input
--control-height-lg   --p-size-large × 1.15 + 16px     34px → 37px   .btn-lg → .text-input--lg
```

### Input Tokens (input-styles.css)

```
--input-height   --control-height-md     32px → 34px  (Don't Know button)
--input-gap      clamp(0.75rem → 1.25rem)
```

---

## Typography

| Element | Font | Weight | Size token | Line height |
|---|---|---|---|---|
| `.display` | Dorian (variable) | 700 | `--display-size` (36px → 52px) | `--line-height-tight` (via `h1`) |
| `h1` / `h2` | Dorian (variable) | 700 | `--h1-size` (28 → 40px), `--h2-size` (22 → 32px) | `--line-height-tight` |
| `h3` / `h4` | Dorian (variable) | 700 | `--h3-size` (22 → 24px), `--h4-size` (18 → 20px) | `--line-height-snug` |
| `.question` | Dorian | 700 | `--p-size-large` (16 → 18px), `letter-spacing: -0.02em` | `--line-height-snug` |
| answer text | Dorian | 600 | `--answer-text-size` (16 → 18px), `letter-spacing: -0.02em` | 1.4 |
| `.form-label` | Dorian | 700 | `--p-size-regular` (14 → 16px) | 1.4 |
| `p` | Inter | 400 | `--p-size-regular` (14 → 16px) | `--line-height-body` |
| inputs | Inter | 400 | 16px, **fixed** - below 16px iOS Safari zooms the page on focus | 1.4 |
| `.form-label--sub` | Inter | 500 | `--p-size-small` (12 → 14px) | |
| `.small` | Inter | 400 | `--p-size-small` (12 → 14px) | `--line-height-body` (on a `p`) |

**Fluid on both axes.** Every scaling size is worked out from the viewport width
(375px → 960px) and from the viewport height (700px → 1100px), and `min()` takes the
smaller - text shrinks when either axis is tight. Same ranges as the fluid padding
scales. Form inputs are the exception: they stay at 16px, because an input below 16px
makes iOS Safari zoom the page on focus.

**Line heights** are font size plus a fixed amount rather than a ratio, so larger text
gets proportionally tighter leading as it scales:

```
--line-height-tight   calc(1em + 0.25rem)    display, h1, h2
--line-height-snug    calc(1em + 0.375rem)   h3, h4, .question
--line-height-body    calc(1em + 6px → 8px)  p, .small (14px / 20px small → 16px / 24px full size)
```

`--heading-gap-*` (space below headings) points at the `--padding-block-*` scale.

**Answer text** is the answer on a draggable or swipe card - `.bingo-card__label`,
`.dropper-card__label`, `.tinderland-card__label`. Figma text style "Text/Lg Semi Bold
Dorian", as three tokens in `:root`: `--answer-text-family`, `--answer-text-size`
(aliases `--p-size-large`) and `--answer-text-weight` (600). The zone labels around
the card stay Inter Regular, `--p-size-regular`, in `--text-secondary`, so the answer
reads as the stronger of the two. A zone label darkens to `--text-primary` on hover,
keyboard focus and `--drop-active`.

**Component text** follows the same tokens: zone and grid-button labels, Story
Question sentences and `.btn` use `--p-size-regular`; validation messages, tooltips,
`.btn-sm`, the Insert Word pill and menu use `--p-size-small`; `.btn-lg` and the love
button counter use `--p-size-large`. Text inputs stay at a fixed 16px.

Headings default colour: `--blu-50`. Body text: `--grey-9`.

---

## HTML Page Skeleton

Every component page uses this shell:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Honesty Box | [Page Title]</title>
    <link rel="stylesheet" href="styles.css" />
    <link rel="stylesheet" href="input-styles.css" />
    <link rel="shortcut icon" href="favicon_blue.png" type="image/x-icon" />
    <style>
      @import url("https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&display=swap");
    </style>
  </head>
  <body>

    <!-- Fixed top header -->
    <header class="site-header" role="banner">
      <a class="brand" href="/" aria-label="Home">
        <!-- [HB logo inline SVG] -->
      </a>
    </header>

    <!-- Primary page content -->
    <main id="main" class="site-main" role="main">
      <div class="main-surface">
        <section class="page">

          <!-- [components go here] -->

        </section>
      </div>
    </main>

    <!-- Fixed bottom navigation -->
    <nav class="bottom-nav" aria-label="Primary">
      <!-- [progress indicator + button-container] -->
    </nav>

    <script src="[page-scripts].js"></script>
  </body>
</html>
```

---

## Q & A Content Pattern

Questions and answers live in separate `.content-wrapper` divs. The answer wrapper removes its top padding to sit tight below the question.

```html
<!-- Question -->
<div class="content-wrapper">
  <div class="content">
    <div class="box-Q">
      <p class="question">Question text here?</p>
    </div>
  </div>
</div>

<!-- Answer -->
<div class="content-wrapper content-wrapper--answer">
  <div class="content">
    <div class="box-A">
      <!-- [input component] -->
    </div>
  </div>
</div>
```

- `.content-wrapper` - full-width, `--padding-block-lg` / `--padding-inline-lg` (16px → 24px), the same as the page gutters
- `.content-wrapper--answer` - removes top padding
- `.content` - `max-width: 640px`, centered, `flex-direction: column`, `gap: --input-gap`
- `.content--text` - text page (headings and paragraphs, e.g. `intro.html`): adds
  `gap: --gap-block-rg` (12px → 16px) between blocks. Opt-in, so question pages are unaffected
- `.box-Q` / `.box-A` - semantic labels for the handoff reader, no styles of their own

---

## Form Input Component

Defined in `input-styles.css`.

```html
<div class="form-field">
  <label class="form-label" for="[id]">Label text</label>
  <p class="form-label--sub">Optional sub-label</p>
  <input class="text-input" type="text" id="[id]" placeholder="..." />
  <!-- Validation message - hidden by default, shown by adding .form-field--invalid to parent -->
  <div class="input-message">
    <svg …></svg>
    <span>This field is required</span>
  </div>
</div>
```

**States via parent modifier:**
- `.form-field--invalid` - shows `.input-message`, highlights border blue
- `.form-field--dont-know` - disables text input when DK button is active

**Sizes** (modifier on `.text-input`): `.text-input--sm` and `.text-input--lg`; none
is medium. Each is the same height as the button of the same size (`.btn-sm`, `.btn`,
`.btn-lg`) - see Control Heights. Text stays 16px at every size. A Don't Know
button directly after the input in an `.input-row` takes the same height (square),
with no size class of its own (`.text-input--sm + .dont-know-btn`).

**Input + Don't Know button side-by-side:**

```html
<div class="input-row">
  <input class="text-input" …>
  <button class="dont-know-btn has-tooltip" type="button" aria-pressed="false"
    aria-label="Don't know" aria-describedby="tip-dk-1">
    🤷
    <span class="tooltip" role="tooltip" id="tip-dk-1">Don't know</span>
  </button>
</div>
```

`.dont-know-btn--active` toggles on the button when selected.

**Every Don't Know button** - in inputs, grids and the answer arena - carries the
same "Don't know" tooltip (see Tooltip). IDs run `tip-dk-1`, `tip-dk-2` … per page.
In the Dropper / Dragger header strip it uses `.tooltip--below`. While the
confirmation menu is open (`.dont-know-btn--active` in a `.dont-know-btn-wrapper`)
the tooltip is hidden.

**Emoji size** is set per button size: XS 1.25rem (20px), `--sm` 1.5rem, `--rg`
1.75rem, `--lg` 2rem. The input and grid Don't Know buttons keep the height of the
input / grid button beside them, and take the emoji of the closest arena size: beside
a small or default input, or an image grid (30 → 34px) 1.25rem, as XS; beside a
large input (34 → 37px) 1.5rem, as `--sm`; beside a text grid (about 38 → 40px)
1.75rem, as `--rg`.

**Form group** (multiple fields stacked):

```html
<div class="form-group">
  <div class="form-field">…</div>
  <div class="form-field">…</div>
</div>
```

**Form group stack** (several groups in one answer, one per aspect): add
`.form-group-stack` to `.box-A`. It spaces the groups by `--input-gap`, the same as
the fields inside each group.

```html
<div class="box-A form-group-stack">
  <div class="form-group">…</div>
  <div class="form-group">…</div>
</div>
```

---

## Grid Button Component

Single-select and multi-select question type. Defined in `input-styles.css`.

```html
<div class="grid-field">
  <div class="grid-group" role="radiogroup" aria-label="[Question text]">
    <button class="grid-btn" type="button" role="radio" aria-checked="false">Option A</button>
    <button class="grid-btn" type="button" role="radio" aria-checked="false">Option B</button>
  </div>
  <!-- Validation message - hidden by default, shown by .grid-field--invalid -->
  <div class="grid-message" aria-live="polite">
    <svg …></svg>
    <span>Please select an option</span>
  </div>
</div>
```

**Selection state:** `.grid-btn--selected` on the active button (JS-managed).

**Layout modifiers on `.grid-group`:**

| Modifier | Effect |
|---|---|
| *(none)* | Horizontal row, buttons share equal width, wrap |
| `.grid-group--col` | Vertical stack, full width |
| `.grid-group--fixed` | Buttons shrink to content width, no stretch |
| `.grid-group--col.grid-group--fixed` | Vertical + content-width |
| `.grid-group--wrap` | Wraps at 4-per-row, last row centred (multiselect) |
| `.grid-group--img-fw` | 4-column full-width image grid |

**Don't Know button alongside grid:**

```html
<div class="grid-wrapper">       <!-- or .grid-wrapper--col / .grid-wrapper--col-fixed -->
  <div class="grid-group">…</div>
  <button class="dont-know-btn" …>🤷</button>
</div>
```

**Image grid button:**

```html
<button class="grid-btn grid-btn--img" type="button" role="radio" aria-checked="false">
  <span class="img-selected-icon"><!-- checkmark SVG --></span>
  <img src="…" alt="…">
</button>
```

---

## Bottom Navigation

```html
<nav class="bottom-nav" aria-label="Primary">
  <!-- Progress indicator -->
  <div class="progress-indicator">
    <div class="progress-bar">
      <span class="progress" style="width: 75%"></span>
    </div>
    <p class="label">75%</p>
  </div>

  <!-- Nav buttons -->
  <div class="button-container">
    <!-- Help -->
    <a class="icon-btn icon-btn-secondary icon-btn-sm has-tooltip" href="#" aria-describedby="tip-help">
      <div class="icon icon-lg" aria-hidden="true"><!-- help SVG --></div>
      <span class="tooltip" role="tooltip" id="tip-help">Help</span>
    </a>
    <!-- Back (disabled on first question) -->
    <a class="icon-btn icon-btn-brand-primary icon-btn-sm btn-nav icon-btn-disabled has-tooltip" href="#" aria-describedby="tip-back">
      <div class="icon" aria-hidden="true"><!-- arrow-left SVG --></div>
      <span class="tooltip" role="tooltip" id="tip-back">Back</span>
    </a>
    <!-- Next -->
    <a class="icon-btn icon-btn-brand-primary icon-btn-sm btn-nav has-tooltip" href="#" aria-describedby="tip-next">
      <div class="icon" aria-hidden="true"><!-- arrow-right SVG --></div>
      <span class="tooltip" role="tooltip" id="tip-next">Next</span>
    </a>
  </div>
</nav>
```

`btn-nav` widens the button to `width: auto` with `padding-inline: --size-20` and `--radius-s` (8px) corners. Below 768px it collapses to a square.

**Sizing and spacing** - all tokens in `:root` in `styles.css`. Height-driven values scale with `dvh` between 900px and 1100px tall; width-driven values scale between 768px and 960px wide (the stage max width).

| Token | Controls | Range |
|---|---|---|
| `--primary-nav-padding-y` | nav vertical padding | 12px at ≤900px tall → 24px at ≥1100px; fixed 12px at ≤767px wide |
| `--prog-bar-p-y` | progress bar vertical padding | 12px → 16px, same heights; fixed 12px at ≤767px wide |
| `--prog-bar-p-x` | progress bar horizontal padding | 12px at ≤768px wide → 16px at ≥960px |
| `--prog-bar-gap` | gap between bar and % label | 8px → 12px, same widths |
| `--primary-nav-btn-gap` | gap between Help, Back and Next | 4px → 8px, same widths |
| `--primary-nav-btn-size` | Help / Back / Next height | 36px; 40px at ≤1024px wide or on touch |
| `--primary-nav-btn-icon-size` | Back / Next arrow | 16px; 20px at ≤1024px wide or on touch |
| `--nav-bottom-height` | space `<main>` reserves for the nav | calculated from the tokens above, so it follows the nav's rendered height |

The % label (`.progress-indicator .label`) is 14px Inter Medium, trimmed to cap height with `text-box-trim`.

---

## Button Classes Summary (`styles.css`)

| Class | Description |
|---|---|
| `.btn` | Base - black bg, white text, `border-radius: --radius-m`. Height is text plus padding; `.text-input` matches it via `--control-height-md` |
| `.btn-lg` / `.btn-sm` | Size variants - `.text-input--lg` / `--sm` match them via `--control-height-lg` / `-sm` |
| `.btn-secondary` | Grey bg, dark text |
| `.btn-ghost` | Transparent, no padding inline |
| `.btn-primary-brand` | Blue bg (`--blu-50`) |
| `.btn-secondary-brand` | Light blue bg (`--blu-00`), blue text |
| `.btn-disabled` | Grey, `cursor: not-allowed` |
| `.btn-with-icon` | Text + 20px icon in a row, 8px apart. Icon is `<span class="icon icon-sm">` with an SVG on `currentColor`; after the text for a suffix (e.g. home "Get started") |
| `.icon-btn` | Square icon-only button, 40×40 |
| `.icon-btn-lg` / `.icon-btn-sm` | 48px / 36px |
| `.icon-btn-secondary` | Grey variant |
| `.icon-btn-brand-primary` | Blue variant |
| `.icon-btn-brand-secondary` | Light blue variant |
| `.icon-btn-disabled` | Disabled variant |
| `.btn-nav` | Nav-specific: `width: auto`, wider padding |
| `.icon-btn-lock` | Lock toggle: 40px, 1px border, 8px corners, grey icon. `.icon-btn-lock--locked` turns the icon black (pair with `aria-pressed="true"`) |
| `.icon-btn-grab` | Drag handle: 40px, 1px border, 8px corners, white, `cursor: grab`. `.icon-btn-grab--dragging` holds the pressed look for a whole drag |

---

## Utility Classes Summary (`styles.css`)

**Text colours:** `.txt-primary`, `.txt-secondary`, `.txt-tertiary`, `.txt-disabled`, `.txt-brand-strong`, `.txt-brand-muted`, `.txt-error-strong`, `.txt-success-strong`

**Padding:** `.u-p-sm` (16px), `.u-p-rg` (32px), `.u-p-lg` (48px) - each with `-t`, `-b`, `-y`, `-x` variants

**Margin:** `.u-m-sm`, `.u-m-rg`, `.u-m-lg` - same directional variants

**Flex wrappers:** `.flex-v-wrapper` (column, 16px gap), `.flex-h-wrapper` (row, 16px gap, wraps)

**Borders:** `.u-border-bottom-primary`, `.u-border-top-primary`

**Visibility:** `.hidden`, `.hidden-mobile`, `.hidden-desktop`, `.hidden-splash`, `.hidden-until-started` (home page, see Survey Started)

**Aside labels:** `.label-aside` (14px Inter italic, `--text-tertiary`) - a note between parts of a question. `.label-aside-instruction` - the same in `--text-brand-muted-dark` (`--blu-70`), for telling the respondent how to answer

---

## Established Files & Scripts

| Script | Used by |
|---|---|
| `scripts/grids-scripts.js` | `grids-basic.html`, `grids-image.html`, `grids-image-full-width.html`, `home.html` (first question panel) |
| `scripts/grids-multiselect-scripts.js` | `grids-basic-multiselect.html` |
| `scripts/inputs-scripts.js` | `inputs.html`, `intro.html` |
| `scripts/love-button.js` | `love-button.html` |
| `scripts/love-button-mid.js` | `love-button-mid.html` |
| `scripts/home.js` | `home.html` |
| `scripts/ai-scripts.js` | `ai.html` |
| `scripts/insert-word.js` | `story-question.html` (demo only - index.html shows the states statically) |
| *(inline `<script>`)* | `expand-image.html` - `showModal()` / `hideModal()` toggle the lightbox |
| *(inline `<script>`)* | `pie-demo.html` - throwaway drag demo; `pie.html` has no script |
| *(inline `<style>` + `<script>`)* | `bubble-demo.html` - throwaway rise and selection demo; `bubble.html` has neither |

---

## Tinderland Card

Swipe card for the Tinderland / Tosser question type. Defined in `tinderland-styles.css`.

```html
<div class="tinderland-card">
  <p class="tinderland-card__label">The one I prefer</p>
</div>
```

**Variants:** `.tinderland-card--image` (adds `<img class="tinderland-card__img">` above the label),
`.tinderland-card--fav` (compact, used inside `.tosser__card-stack`).

**States** (applied by JS as the pointer moves):

| Modifier | Meaning |
|---|---|
| *(none)* | Idle - `--surface-brand-muted` surface, 2px `--border-highlighted-brand` border (as `.bingo-card`) |
| `.tinderland-card:hover` | Pointer over the card - shadow from `--shadow-card` to `--shadow-card-lifted` |
| `.tinderland-card--pressed` | Held down - deeper shadow, `--surface-brand-strong` (vivid blue), label turns `--text-primary-inverted`, `scale: 0.95` + `rotate: 6deg` (also `:active`). Separate `scale` / `rotate` properties, not `transform`; the Tosser arena centres the card with the `translate` property (not `transform: translate()`) so it turns about its own centre |
| `.tinderland-card--swipe-l` | Swiping left (reject) - yellow tint, amber border |
| `.tinderland-card--swipe-r` | Swiping right (prefer) - green tint, green border |

---

## Answer Arena

Shared layout primitive (`styles.css`) for any question type that needs a bounded
play area rather than a stacked form. Fills the space below the question and anchors
its furniture to its own edges. Used by the Tosser, Bingo, Dropper, Dragger, Pie and Bubble question types.

```html
<div class="answer-arena-section box-A">
  <div class="answer-arena">
    <div class="answer-arena__progress"><!-- step-dot-track --></div>
    <div class="answer-arena__dont-know"><!-- dont-know-btn-wrapper --></div>
    <!-- question-type content: swipe card, bingo board, … -->
  </div>
</div>
```

- `.answer-arena-section` - `flex: 1` wrapper, direct child of `<main>`; provides the page gutters
  at the sides and bottom. No top padding - the question's `.content-wrapper` above supplies the gap
- `.answer-arena` - grey surface, `position: relative`, centres its content
- `.answer-arena--board` - opt-in modifier making the arena a `container-type: size`
  query container, so its contents can size themselves against the arena in `cqw` /
  `cqh` / `cqmin` instead of against the viewport. Used by the Bingo board, which has
  to fit whatever height is left with no scrolling. Not applied to `.answer-arena`
  itself so the Tosser arena is unaffected
- `.answer-arena--brand` - light blue surface (`--surface-brand-muted`) in place of the
  grey. Same border, corners and layout. Used by the Bubble question type
- `.answer-arena__progress` - step dots, centred 16px from the top edge
- `.answer-arena__dont-know` - Don't Know button, centred 16px from the bottom edge

---

## Tosser Arena

The Tinderland swipe card in an `.answer-arena`. Only the swipe-specific pieces
live in `tinderland-styles.css`.

```html
<div class="answer-arena-section box-A">
  <div class="answer-arena" role="region" aria-label="Swipe card">
    <div class="tosser__side-label tosser__side-label--left" aria-hidden="true"><span>…</span></div>
    <div class="tosser__side-label tosser__side-label--right" aria-hidden="true"><span>…</span></div>
    <div class="answer-arena__progress"><!-- step-dot-track --></div>
    <div class="answer-arena__dont-know"><!-- dont-know-btn-wrapper --></div>
    <div class="tinderland-card">…</div>
  </div>
</div>
```

- `.tosser__side-label--left/--right` - 32px full-height columns; the `<span>` is rotated
  ±90° so its centre sits 16px from the edge. `aria-hidden` - decorative
- `.tosser__options` - optional pair of images pinned to the arena edges (`.tosser__option-img`)
- `.tosser__card-stack` - stacked `.tinderland-card--fav` cards instead of a single card

---

## Bingo Board

Drag-and-drop question type. A card in the centre of a 3 × 3 board is dragged onto
one of the eight surrounding drop zones. Defined in `bingo-styles.css`, inside an
`.answer-arena`.

**Flexbox, not CSS Grid** - three `.bingo-board__row` rows of three
`.bingo-board__cell` cells. Cells use `flex: 1 1 33.3333%`, not `flex: 1`: a zero
basis lets the card image's intrinsic aspect ratio clamp the centre cell narrower
than the other two.

```html
<div class="bingo-board" role="radiogroup" aria-label="[Question text]">
  <div class="bingo-board__row" role="presentation">
    <div class="bingo-board__cell" data-cell="1">
      <button class="bingo-target" type="button" role="radio" aria-checked="false">
        <span class="bingo-target__label">One</span>
      </button>
    </div>
    <!-- cells 2, 3 -->
  </div>
  <div class="bingo-board__row" role="presentation">
    <!-- cell 4 -->
    <div class="bingo-board__cell bingo-board__cell--card" data-cell="5">
      <div class="bingo-card">
        <img class="bingo-card__img" src="…" alt="…" />
      </div>
    </div>
    <!-- cell 6 -->
  </div>
  <!-- row 3: cells 7, 8, 9 -->
</div>
```

- `.bingo-board` - fills the arena; its vertical padding is the fixed clearance that
  keeps the board clear of the progress dots and Don't Know button
- `.bingo-board__cell` - one ninth; the inset is what makes the eight drop
  zones read smaller than the card

**Spacing is fluid, not fixed.** Three shared variables, declared once in
`bingo-styles.css`:

| Variable | Controls | Value |
|---|---|---|
| `--bingo-board-pad-top` | clearance for the progress dots | `40px` - **fixed** |
| `--bingo-board-pad-bottom` | clearance for the Don't Know button | `48px` - **fixed** |
| `--bingo-board-pad-inline` | board gutter | `24px` - **fixed** (8px on mobile) |
| `--bingo-cell-inset` | inset inside each cell, both axes | `clamp(8px, 4cqmin, 24px)` |

Fixed insets are what push the board past the bottom of the arena - three rows of a
fixed 40px inset is 240px of padding before a single zone is drawn. Each clamp gives
full size on a large screen and shrinks smoothly in both directions as the window
does, so the drop zones get the space back.

**The units are container units, not `vh` / `vw`.** They measure the arena, not the
window, and that is what makes them work. The arena is the viewport minus the two
fixed navs, the question and the section padding - roughly 280px that never shrinks -
so a window going 900px to 600px tall loses a third of its height while the arena
loses half. A `vh`-based inset therefore moves at about half the rate of the space it
is protecting and barely appears to respond; `cqh` moves at exactly the right rate.
`.answer-arena--board` is what makes the arena measurable.

**The board wrapper is fixed - it never clamps and never scales.** Its whole job is to
reserve the arena furniture, which is a fixed size pinned to the arena's own edges: dot
track 20px at 16px from the top, Don't Know button 32px at 16px from the bottom. None
of that shrinks with the window, so the space kept clear for it must not shrink either.
Any fluid value there, however carefully clamped, eventually crosses under the button
and puts a drop zone behind it.

**The scaling happens one level in, on the cells.** That is the right place for it -
the cell inset is interior space with nothing underneath it, so it can give way freely
as the arena shrinks without colliding with anything. `--bingo-cell-inset` uses `cqmin`
because it sets the gap on all four sides of a zone and must answer to whichever axis
is tighter: height on a wide short desktop window, width on a tall narrow phone.

The variables are declared on the boards rather than
`:root`, since container units resolve against the nearest ancestor container and
`:root` sits outside the arena; the cells inherit them. The mobile breakpoint retunes
the variables themselves rather than the rules that use them, so both boards pick the
change up.
- `.bingo-board__cell--card` - centre cell (5), no inset, so the card fills its area
- `.bingo-target` - a drop zone. A `<button>` so the question is answerable by keyboard
  or tap without a drag; `data-cell` (1–9) is the value logged to the back end
- `.bingo-target--img` - image zone: the picture fills the zone corner to corner
  (no inset, `overflow: hidden` to clip it to the rounded corners), with
  `.bingo-target__img` in place of `.bingo-target__label`. `object-fit: cover`, so
  any aspect ratio the client supplies fills the zone rather than letterboxing. The
  border draws over the top, so every zone state reads the same as on a text zone.
  The `alt` text is the zone's accessible name
- `.bingo-card` - the draggable card; drop shadow, `cursor: grab`. A centred flex
  column, so whichever content it holds sits in the middle on both axes. At rest it
  has a 2px `--border-highlighted-brand` border and `--surface-brand-muted` fill, so
  it stands apart from the drop zones around it
- `.bingo-card__label` - text-card content, in place of `.bingo-card__img`. Answer
  text style (see Typography). Identical to `.tinderland-card__label`, so a text card reads the same on a Bingo board as it
  does on a Tosser card. No variant class on `.bingo-card` itself - swapping the child
  is the whole difference
- `.bingo-card__img` - `object-fit: cover`, so any aspect ratio the client supplies
  fills the card cleanly

**States** (no JavaScript - the host app applies these during a drag):

| Modifier | Meaning |
|---|---|
| `.bingo-card:hover` | Pointer over the card - drop shadow animates from 10% to 20% opacity |
| `.bingo-card--pressed` | Card grabbed - `--surface-brand-strong` (vivid blue, matching the border), label turns `--text-primary-inverted`, `scale(0.95) rotate(6deg)`; eases back to flat on release (also `:active`) |
| `.bingo-target--drop-active` | Card is being dragged over this zone - brand border, muted blue fill |
| `.bingo-target--filled` | Card placed here, answer recorded - brand border, subtle blue fill |

`.bingo-target` also has `:hover` / `:focus-visible` - brand border and muted blue
fill, the same look as `--drop-active`. The modifier exists as well as the pseudo-class
because a touch drag does not fire `:hover` over the zone being dragged onto.

**Zone-count variants** - a board with fewer than eight zones keeps the same 3 × 3,
with only the cells it needs occupied. The `-4-corners` pages are the
four-zone case: zones in the four corners, card in the centre, and the four edge
cells present but empty.

| Class | Applies to | Effect |
|---|---|---|
| `.bingo-board__cell--empty` | an unoccupied cell | marker only, no styles of its own |

The empty cell still takes its share of the row, and that is the whole point - remove
it and the corners stop being corners. `--empty` carries no styles for the same reason
`.box-Q` / `.box-A` don't: it is there so a developer reading the markup can see the
gap is deliberate.

This is the approach kept after comparing it against two alternatives that have since
been removed: a `--fill` board that redistributed the cells so four zones filled it,
and a CSS Grid board with 2 × 2 tracks and the card spanning them. Both made the four
zones larger; neither read as the same component as the eight-zone board.

**Variants:** the full matrix - two card types × two zone types × two zone counts.

| Page | Card | Zone content | Zones |
|---|---|---|---|
| `bingo-img_text.html` | image | text | eight |
| `bingo-img_text-4-corners.html` | image | text | four, in the corners |
| `bingo-img_img.html` | image | image | eight |
| `bingo-img_img-4-corners.html` | image | image | four, in the corners |
| `bingo-text_text.html` | text | text | eight |
| `bingo-text_text-4-corners.html` | text | text | four, in the corners |
| `bingo-text_img.html` | text | image | eight |
| `bingo-text_img-4-corners.html` | text | image | four, in the corners |

The naming is `bingo-[card content]_[zone content]` with the zone count appended when
it is not the default eight. All Bingo imagery comes from `images/bingo_images/` -
`man.png` on the card, the four brand marks on the zones. The eight-zone board cycles
those four twice, since it is a layout reference and only four exist. `data-cell` is the zone index within that variant, so it
runs 1–9 on the eight-zone board (5 being the card) and 1–4 on the four-zone board,
where the card and the empty cells carry no `data-cell` at all.

---

## Dropper and Dragger

Drag-and-drop question type: a card in a header strip is dragged onto one of a list
of zones below it. Two client-facing names for the same component in two
orientations, both defined in `dropper-styles.css`:

- **Dropper** - horizontal zones, stacked top to bottom (`dropper-*.html`)
- **Dragger** - vertical zones, side by side left to right (`dragger-*.html`)

The class names use `dropper` for the shared parts in both. Sits inside an
`.answer-arena`, like Bingo and Tosser, but does not use the arena's own
`__progress` / `__dont-know` slots: the step counter and Don't Know button belong to
the header strip instead.

```html
<div class="answer-arena-section box-A">
  <div class="answer-arena">
    <div class="dropper">

      <!-- Header strip: counter left, card centred, Don't Know right -->
      <div class="dropper-top">
        <div class="dropper-top__progress">
          <div class="step-counter" role="progressbar" aria-label="Card 1 of 8"
            aria-valuenow="1" aria-valuemin="1" aria-valuemax="8">1 / 8</div>
        </div>
        <div class="dropper-card">
          <span class="dropper-card__label">Text</span>
        </div>
        <div class="dropper-top__dont-know"><!-- dont-know-btn-wrapper --></div>
      </div>

      <!-- Zones - Dropper -->
      <div class="answer-dropper-area" role="radiogroup" aria-label="[Question text]">
        <button class="horizontal-answer-drop-area" type="button" role="radio"
          aria-checked="false" data-zone="1">
          <span class="horizontal-answer-drop-area__label">One</span>
        </button>
        <!-- one per zone -->
      </div>

      <!-- Zones - Dragger: add --vertical, swap the zone classes -->
      <div class="answer-dropper-area answer-dropper-area--vertical" role="radiogroup" aria-label="[Question text]">
        <button class="vertical-answer-drop-area" type="button" role="radio"
          aria-checked="false" data-zone="1">
          <span class="vertical-answer-drop-area__label">One</span>
        </button>
      </div>

    </div>
  </div>
</div>
```

- `.dropper` - fills the arena (`align-self: stretch`), column of header strip + zones
- `.dropper-top` - header strip. Its padding and the pinned positions of the counter
  and Don't Know button share two local variables, `--dropper-top-inset-block` /
  `--dropper-top-inset-inline` (`--padding-block-rg` / `--padding-inline-rg`, 12 → 16px),
  so they always line up with the top of the card
- `.dropper-card` - the draggable card. Shrinks to fit its copy and wraps if long.
  `.dropper-card--image` swaps the chip padding for a 4px inset around
  `<img class="dropper-card__img">` (`max-height: 106px` - placeholder until a final
  spec). Same resting look (2px brand border, muted blue fill), shadow and press
  treatment as `.bingo-card`
- `.answer-dropper-area` - the zone list; `flex: 1` divides the remaining height (or
  width, with `--vertical`) evenly. No scrolling - the zones compress to fit
- `.horizontal-answer-drop-area` - a Dropper zone: full-width row, label left-aligned,
  hairline border on top
- `.vertical-answer-drop-area` - a Dragger zone: full-height column, label centred at the
  top. Side padding is the smallest step (`--padding-inline-xxs`) so ten columns still
  fit on a phone
- `data-zone` - the zone index, 1 to n, top to bottom (Dropper) or left to right
  (Dragger). The value logged to the back end. Zones are `<button role="radio">` so
  the question can be answered by tap or keyboard without a drag

Every zone carries a full 1px border at all times, transparent on the edges that
are not showing, so a state change only ever changes `border-color` and the label
never shifts. The end zones take the arena's bottom corner radius so a highlighted
border follows the curve.

**States** (no JavaScript - the host app applies these during a drag):

| Modifier | Meaning |
|---|---|
| `.dropper-card:hover` | Pointer over the card - shadow from `--shadow-card` to `--shadow-card-lifted` |
| `.dropper-card--pressed` | Card grabbed - `--surface-brand-strong` (vivid blue, matching the border), label turns `--text-primary-inverted`, `scale(0.95) rotate(6deg)` (also `:active`) |
| `.horizontal-answer-drop-area--drop-active` / `.vertical-…--drop-active` | Card is being dragged over this zone - brand border, muted blue fill |
| `.horizontal-answer-drop-area--filled` / `.vertical-…--filled` | Card placed here, answer recorded - brand border, subtle blue fill |

Zones also have `:hover` / `:focus-visible`, the same look as `--drop-active`.

**Variants:**

| Page | Card | Zones |
|---|---|---|
| `dropper-text_text.html` | text | ten, horizontal |
| `dropper-image_text.html` | image | ten, horizontal |
| `dragger-text_text.html` | text | ten, vertical |
| `dragger-image_text.html` | image | ten, vertical |

---

## AI Chat

Conversational question type. Defined in `ai-styles.css`; the page `<body>` takes `.ai-body`.

```html
<div class="message-thread" role="log" aria-label="Conversation" aria-live="polite">
  <div class="message message--ai">
    <p class="message-text">Question from the AI</p>
    <div class="hb-icon hb-icon--sm" aria-hidden="true"><!-- avatar SVG --></div>
  </div>
  <div class="message message--user">
    <p class="message-text">User reply</p>
  </div>
</div>
```

- `.message--ai` - left-aligned plain text; the avatar appears below the text when it is still the AI's turn
- `.message--user` - right-aligned pill on `--surface-brand-muted`
- `.hb-icon` - platform avatar; `--xs` (24px), `--sm` (32px), `--md` (48px)

**Chat dock** - fixed above the bottom nav:

```html
<div class="ai-chat-dock">
  <div class="ai-chat-input">
    <textarea class="ai-chat-textarea" rows="1" aria-label="Write a message"></textarea>
    <div class="ai-chat-actions">
      <button class="icon-btn ai-chat-btn--mic" …>…</button>
      <button class="icon-btn icon-btn-brand-primary" …>…</button>
    </div>
  </div>
</div>
```

`.ai-chat-input` takes a blue border on `:focus-within`.

---

## Insert Word

Fill-in-the-blank question type. A button sits inline in a sentence of plain text;
tapping it opens a menu of words, the chosen word replaces the button's content, and
tapping the word again reopens the menu to change it. Defined in `insert-word-styles.css`.

Everything is a `<span>` or `<button>` because it lives inside a `<p>`.

```html
<p class="insert-word-sentence">
  I'd say that I am
  <span class="insert-word">
    <button class="insert-word__trigger" type="button" aria-haspopup="menu" aria-expanded="false" aria-label="Choose a word">
      <span class="insert-word__face insert-word__face--icon" aria-hidden="true"><!-- add SVG, 20px --></span>
    </button>
    <span class="insert-word-menu" role="menu" aria-label="Choose a word">
      <span class="insert-word-menu__caret" aria-hidden="true"></span>
      <span class="insert-word-menu__frame">
        <span class="insert-word-menu__options">
          <button class="insert-word-menu__option" type="button" role="menuitemradio" aria-checked="false">very</button>
          <!-- one per word -->
        </span>
      </span>
    </span>
  </span>
  socially conscious
</p>
```

- `.insert-word__trigger` - the hit area: 40px tall, no fill. The 4px above and below
  the face is invisible tap space, so the visible part can stay 32px in a line of text
- `.insert-word__face` - the visible 32px brand-blue pill holding the chosen word
- `.insert-word__face--icon` - empty state: 32px circle with the add icon. Remove it,
  put the word in the face and drop the trigger's `aria-label` once a word is chosen
- `.insert-word-menu` - opens below the trigger, centred, caret pointing up. Same
  caret layering as the Don't Know menu

**States:**

| Modifier | Meaning |
|---|---|
| `.insert-word__face--icon` | No word chosen yet |
| `.insert-word--open` (wrapper) | Menu visible, face darkens to `--blu-80`. Pair with `aria-expanded="true"` |
| `.insert-word-menu__option--selected` | The word currently in the sentence. Pair with `aria-checked="true"` |

Hover on the face is `--blu-60`; pressed (`:active`) is `--blu-80`, the same as open.

**Menu variants** (modifier on `.insert-word-menu`):

| Modifier | Effect |
|---|---|
| *(none)* | One row of words |
| `.insert-word-menu--multi-row` | Words four to a row in equal-width columns, menu 190px wide; a short last row is centred. Tune with `--insert-word-menu-width` / `--insert-word-menu-columns` |
| `.insert-word-menu--input` | `<input class="insert-word-menu__input">` (204 × 40px, dark border) in place of `.insert-word-menu__options`. Popup is `role="dialog"`, trigger `aria-haspopup="dialog"`. The typed word goes in the face |

**Story Question** (`story-question.html`) - `.story-question` on `.box-A` stacks Insert Word
sentences 20px apart, with `.label-aside` / `.label-aside-instruction` notes between them.

---

## Expand Image

A stimulus image shown with a question, with a button in its top right corner that
opens it full size in a lightbox. Defined in `expand-image-styles.css`. The image is
not an answer option, so it has no selected state.

```html
<div class="box-A expand-image-answer">
  <div class="expand-image">
    <img class="expand-image__img" src="…" alt="…" />
    <button class="expand-image__btn" type="button" aria-label="Expand image"
      aria-haspopup="dialog" aria-controls="image-lightbox" onclick="showModal()">
      <!-- arrow-expand SVG, 20px -->
    </button>
  </div>
  <div class="form-field">…</div>
</div>

<!-- Outside <main>, so it covers the fixed header and bottom nav -->
<div class="image-lightbox" id="image-lightbox" role="dialog" aria-modal="true" aria-label="Enlarged image">
  <div class="image-lightbox__overlay" onclick="hideModal()"></div>
  <div class="image-lightbox__frame">
    <img class="image-lightbox__img" src="…" alt="…" />
    <button class="image-lightbox__close" type="button" aria-label="Close image" onclick="hideModal()">
      <!-- cancel SVG, 20px -->
    </button>
  </div>
</div>
```

- `.expand-image-answer` - column on `.box-A`: thumbnail above the field, 24px gap
- `.expand-image` - thumbnail wrapper, `position: relative`, 2px grey border, centred
- `.expand-image__img` - capped at 280px wide and 40dvh tall; width follows height
- `.expand-image__btn` - 36px frosted square (`--grey-1` at 80%, 2px blur), 6px from
  the top right. Icon is `--text-tertiary` at rest, `--black` on hover / focus
- `.image-lightbox` - fixed full-screen layer, `z-index: 50` (above the navs at 10,
  below the loader at 100). Hidden until `.image-lightbox--open`
- `.image-lightbox__overlay` - `rgba(0,0,0,0.6)` backdrop; clicking it closes
- `.image-lightbox__img` - longest side capped at 80dvh, and width also capped to the
  screen minus gutters so it never overflows on mobile
- `.image-lightbox__close` - 36px solid grey square with border and drop shadow

**Behaviour:** a short inline `<script>` on the page. `showModal()` adds
`.image-lightbox--open` and focuses the close button; `hideModal()` removes it and
returns focus to the expand button. Escape also closes.

## Pie

Share-of-100% question type. The options are slices of one stacked bar; the
respondent drags the dividers between slices up or down to resize them. Defined in
`pie-styles.css`, inside an `.answer-arena`.

```html
<div class="answer-arena-section box-A">
  <div class="answer-arena">
    <div class="pie" role="group" aria-label="[Question text]">

      <div class="pie-slice pie-slice--colour-1" data-option="1" style="--pie-share: 25">
        <div class="pie-slice__details">
          <div class="chip pie-slice__label">
            <span class="chip__swatch" aria-hidden="true"></span>
            <span class="pie-slice__name">BBC</span>
          </div>
        </div>
        <div class="pie-slice__bar">
          <span class="chip pie-slice__percentage">25%</span>
        </div>
        <div class="pie-slice__control-column"></div>
      </div>

      <!-- one divider between each pair of slices -->
      <div class="pie-divider">
        <div class="pie-divider__controls">
          <button class="icon-btn icon-btn-lock pie-divider__lock" type="button"
            aria-pressed="false" aria-label="Lock the divider between BBC and ITV">…</button>
          <div class="icon-btn icon-btn-grab pie-divider__grab" role="slider" tabindex="0"
            aria-orientation="vertical" aria-label="Divider between BBC and ITV"
            aria-valuemin="0" aria-valuemax="100" aria-valuenow="25"
            aria-valuetext="BBC 25%, ITV 25%">…</div>
        </div>
      </div>

      <!-- next slice … -->
    </div>
  </div>
</div>
```

- `.pie` - fills the arena edge to edge, so the dividers run to the arena's border. The
  content is held in from the sides by `--pie-details-inset` / `--pie-controls-inset`
  (fluid, see below). No rules of its own: the arena's border is its top and bottom edge
- `.pie-slice` - one option. `--pie-share` (0-100, inline) is its `flex-grow` on a
  zero basis, so slice heights are exactly proportional to their shares
- `.pie-slice--colour-1` … `--colour-4` - blue, yellow, red, green. Each sets
  `--pie-slice-colour` for the bar and the swatch. Add one per extra option
- `.pie-slice__details` / `__bar` / `__control-column` - three equal columns,
  `--pie-column-gap` apart (16px at 375px wide → 24px at 960px). The control column is empty; it keeps the bar centred
  and the divider controls sit over it
- `.pie-slice__label` / `.pie-slice__percentage` - the label chip (swatch + name) and
  percentage chip, both global `.chip`s (see Chip). The label chip sits at the left of
  the details column and keys its swatch to the slice by setting `--chip-swatch-colour`.
  The percentage chip is inside the bar in the markup (one copy of the number), and on
  desktop is positioned out to the right-hand end of the details column. Their columns sit at
  `z-index: 2`, above the dividers (`1`), so when a slice is thin the chip covers the line rather than
  the line cutting through the text
- The arena around a Pie doesn't clip (`.answer-arena:has(> .pie)`), so a chip centred
  on a thin first or last slice shows in full, half over the arena border. When it
  does, a container query (`height < 2rem` on the chip's column) gives it a 1px
  `--border-primary` outline, the arena's own border colour. The pie clips itself instead, with a
  `clip-path` polygon: the arena's rounded rectangle plus a 32px strip above and below,
  between the corners, so a divider near the top or bottom stops at the curve of the
  corners while the chips can still overhang
- `.pie-divider` - the 1px line between two slices. n slices have n - 1 dividers,
  none at the top or bottom edge. Its controls sit on a zero-height row centred on
  the line, so they never change the slices' proportions
- `.pie-divider__controls` - spans the right-hand column exactly; the lock is centred
  in it, the grab handle is flush right
- `data-option` - the option index, 1 to n, top to bottom. Each option's share is the
  value logged to the back end; the shares always total 100

**States** (no JavaScript - the host app applies these):

| Modifier | Meaning |
|---|---|
| `.icon-btn-grab--dragging` | On the grab handle for the length of a drag |
| `.pie-divider--locked` | Divider locked: it can't be dragged. Pair with `.icon-btn-lock--locked` + `aria-pressed="true"` on the lock and `aria-disabled="true"` on the grab handle |

As a divider moves, the host app updates `--pie-share` and the percentage text on the
two slices either side, and `aria-valuenow` / `aria-valuetext` on the grab handle.

**Mobile** (below 768px) - same markup, retuned through the Pie's spacing variables
in the same way as the Bingo board:

| Variable | Desktop | Mobile |
|---|---|---|
| `--pie-details-inset` | 40px at 768px wide → 80px at 960px, left of the label chip | `--padding-inline-rg` (12 → 16px) |
| `--pie-controls-inset` | the same as `--pie-details-inset`, right of the controls | 8px at 375px wide → 24px at 960px (about 19px at 767px) |
| `--pie-column-gap` | `--padding-inline-lg` (24px from 960px wide) | the same token, 16px at 375px |

The percentage chip drops back into the bar and is centred on
it. A long name wraps inside its label chip.
The lock leaves the centre of the right column and sits beside the grab handle, 4px
apart.

**Demo:** `pie-demo.html` is a throwaway copy of `pie.html` with an inline script at
the foot of the page, so the drag can be tried. `pie.html` itself has no script.

---

## Bubble

Multi-select question type. Answer words float up a light blue arena from bottom to
top, each rising once, and the respondent taps or clicks the ones they want. Any
number can be chosen. A chosen word is hidden as soon as it is tapped, so a choice can't be
undone. Defined in `bubble-styles.css`, inside an
`.answer-arena.answer-arena--brand`.

```html
<div class="answer-arena-section box-A">
  <div class="answer-arena answer-arena--brand">
    <div class="bubble-field" role="group" aria-label="[Question text]">
      <button class="bubble-btn" type="button" role="checkbox" aria-checked="false"
        data-option="1" style="--bubble-x: 33.8; --bubble-y: -2.3">Honest</button>
      <!-- one per word -->
    </div>
  </div>
</div>
```

- `.bubble-field` - absolutely fills the arena; the layer the bubbles are positioned in
- `.bubble-btn` - one word. 48px pill, white, 1px `--blu-30` border (Figma's
  "border-secondary-brand", not yet a semantic token), `--radius-xl` corners, 20px side
  padding. Answer text style (see Typography), one line, sized to its word.
  `role="checkbox"`, as on the multi-select grid
- `--bubble-x` / `--bubble-y` (inline, unitless 0-100) - position across and down the
  arena. The bubble is also offset by the same percentage of its own size, so 0 is flush
  with the left / top edge and 100 flush with the right / bottom, and a long word between
  0 and 100 never hangs off the side. Outside that range it sits part-way out, as with a
  bubble leaving the top
- `data-option` - the word's index, 1 to n, in arrival order. The chosen set is the value
  logged to the back end

The page is a static snapshot of the bubbles part-way up, at the positions in the Figma
frame. In the live question the host app moves each bubble once from below the bottom
edge to above the top edge, using `--bubble-x` as its lane.

**States** (no JavaScript - the host app applies these):

| Modifier | Meaning |
|---|---|
| `:hover` | Light blue fill (`--surface-brand-muted`) |
| `:focus-visible` | 2px `--border-highlighted-brand` outline, 2px offset |
| `:active` | Pressed - the blue hit look while held (CSS only, so the static page responds) |
| `.bubble-btn--selected` | Chosen - the hit look: `--surface-brand-strong` fill, `--text-primary-inverted` text, border unchanged. Pair with `aria-checked="true"` |
| `.bubble-btn--popped` | Hidden once chosen - `visibility: hidden`, no transition. Added with `--selected` on tap |

Two classes rather than one so the static page can show the hit look (`--selected` alone,
on "Innovative") without hiding it.

**Demo:** `bubble-demo.html` is a throwaway copy of `bubble.html`. An inline `<style>`
adds `.bubble-field--rising`: each bubble starts at `top: 100%` and animates
`translateY(calc(-100cqh - 100%))` once, linear over 12s, after its inline
`--bubble-delay` (1.5s apart). The arena takes `.answer-arena--board` so `cqh` measures
it. Reduced motion keeps the static snapshot. An inline script adds `.bubble-btn--selected`,
`.bubble-btn--popped` and `aria-checked="true"` on click. Refresh to run it again.

---

## Chip

Small grey label for text that sits on a busy or coloured surface. Defined in
`styles.css`. First used by the Pie question type.

```html
<span class="chip">25%</span>

<!-- With a colour key -->
<span class="chip" style="--chip-swatch-colour: var(--blu-50)">
  <span class="chip__swatch" aria-hidden="true"></span>
  BBC
</span>
```

- `.chip` - `--surface-secondary`, 4px padding, 4px corners, `--p-size-regular` text,
  sized to its content and kept to one line (`white-space: nowrap`; override where a
  long label should wrap, as the Pie does on mobile)
- `.chip__swatch` - optional 12px dot before the text, `--padding-inline-xs` (4px at
  375px wide → 8px at 960px) from it. Colour from `--chip-swatch-colour`, set on the
  chip or any ancestor; falls back to the text colour

---

## Switch Nav

A tab bar: a row of switch buttons on a grey track, exactly one active. Selecting a
button switches the content below it. Defined in `switch-nav-styles.css`.

```html
<div class="switch-nav" role="tablist" aria-label="[What the tabs switch]">
  <button class="switch-btn switch-btn--active" type="button" role="tab" aria-selected="true">
    <span class="switch-btn__icon" aria-hidden="true"><!-- 20px SVG, fill="currentColor" --></span>
    <span class="switch-btn__label">Start</span>
  </button>
  <button class="switch-btn" type="button" role="tab" aria-selected="false">…</button>
</div>

<!-- Icon only: --icon on the track and on each button, aria-label for the name -->
<div class="switch-nav switch-nav--icon" role="tablist" aria-label="[…]">
  <button class="switch-btn switch-btn--icon switch-btn--active" type="button"
    role="tab" aria-selected="true" aria-label="Start">
    <span class="switch-btn__icon" aria-hidden="true">…</span>
  </button>
</div>
```

- `.switch-nav` - 40px track, `--switch-nav-surface` (`#f0f0f0`, not in the colour
  scale yet) with a `--border-primary` border and `--radius-m` corners. 2px inset, 4px
  between buttons
- `.switch-nav--icon` - 3px inset, 6px between buttons, so each 34px button sits in a 40px slot
- `.switch-btn` - 34px tall, 8px side padding, 4px icon-to-label gap, 10px corners
  (concentric with the track). Inter Medium, `--p-size-regular`, `-0.02em`. Icon and
  label are `--grey-8`; the icon is an inline SVG on `currentColor`, so it follows
- `.switch-btn--icon` - 34px square, 22px icon, no label
- A transparent 1px border is always present, so the active border never shifts the content

**States:**

| Modifier | Meaning |
|---|---|
| *(none)* | Not selected - bare on the track, `--grey-8` |
| `:hover` / `:active` | Icon and label darken to `--black` |
| `:focus-visible` | 2px `--border-highlighted-brand` outline, 2px offset |
| `.switch-btn--active` | Selected - white pill, `--border-primary` border, `--black`. Pair with `aria-selected="true"` |

No JavaScript - the host app moves `--active` and `aria-selected` when a button is chosen.

**Mobile** (below 768px) - same markup. Icon + text buttons that are not active collapse
to the icon-only size (34px square, 22px icon), so only the active button shows its
label. The hidden labels are clipped, not removed, so they still name the buttons for
screen readers. A 1px side margin on each collapsed button spaces them as in the
icon-only nav: 6px between icons, 3px from the track ends.

---

## Background Texture

A large decorative swoosh behind every page, from the home page Figma frame
(1440 × 1024). Pure CSS in `styles.css` - there is no markup, so every page that links
`styles.css` has it.

- `body::before` - fixed, viewport-sized layer. `z-index: -1` puts it above the page
  background and below all content, so the white card and every component paint over it
- `.site-header::before` - the same layer inside the header, clipped to it
  (`.site-header` has `overflow: hidden`). The header keeps its solid `--blu-00` fill, so
  content scrolling under it stays hidden, while the swoosh still runs behind the logo.
  Both layers are sized from the top left of the viewport, so they line up exactly
- The shape is a CSS mask (`--bg-texture-image`, the Figma path pre-rotated -45°) over a
  `--blu-10` fill at 30% opacity, so the colour stays a token
- Position: centred on the screen and moved by `--bg-texture-offset-x` (245.78px) /
  `--bg-texture-offset-y` (-200.22px), from the Figma frame
- **Scaling** - fixed at the Figma size up to 1900px wide. Above that,
  `--bg-texture-size` and both offsets grow with the viewport (each Figma value ÷ 1900,
  in `vw`), so the shape stays the same proportion wider than the screen

---

## Home Panels

The home page's "pages" - Home (welcome splash), Cookies, About and Honesty Box, one
per switch nav tab, plus the first question - stacked in the same place inside `<main>`.
Everything happens in `home.html`; nothing navigates. Defined in `styles.css`.

The switch nav is the icon-only variant (`.switch-nav--icon`, `.switch-btn--icon`), so
each tab is named by its `aria-label`.

```html
<main id="main" class="site-main" role="main">
  <div class="home-panels">
    <section class="page splash-screen home-panel home-panel--active" id="home-panel-home"
      role="tabpanel" aria-labelledby="home-tab-home">…</section>
    <section class="page home-panel" id="home-panel-cookies"
      role="tabpanel" aria-labelledby="home-tab-cookies">
      <div class="content-wrapper">
        <div class="content content--text">
          <h2>Cookie Usage</h2>
          <p>…</p>
        </div>
      </div>
    </section>
    <!-- First question - not a tab, shown when the survey starts -->
    <section class="page home-panel" id="home-panel-question">…</section>
  </div>
</main>

<!-- In the bottom nav: each tab names its panel -->
<button class="switch-btn switch-btn--icon switch-btn--active" type="button" role="tab"
  aria-selected="true" id="home-tab-home" aria-controls="home-panel-home" aria-label="Home">…</button>
```

- `.home-panels` - fills `<main>` and positions the panels. Timing comes from the
  `--page-transition-*` variables (see Page Transitions)
- `.home-panel` - hidden: laid over the active panel, faded out, 16px below its place,
  `visibility: hidden` once the fade ends (so it can't be clicked, focused or read out)
- `.home-panel--active` - the page on show, back in the flow so `<main>` grows with a
  long page. Pair with `aria-selected="true"` on its tab

**Behaviour:** moving `--active` does the whole change in CSS. The current panel fades
out and moves down, then the new one fades in and rises up, delayed by the out duration
so they never overlap. With reduced motion it fades only. `scripts/home.js` moves
`.home-panel--active`, `.switch-btn--active` and `aria-selected` when a tab is clicked.
The welcome Lotties play once on first load, not on returning to Home.

---

## Page Transitions

One look for every change of page on the home page, defined in `styles.css`: old
content fades out and moves down, then new content fades in and rises up. Used when
switching tabs and when the survey starts.

| Variable | Value | Controls |
|---|---|---|
| `--page-transition-shift` | 16px | how far content moves in and out |
| `--page-transition-out` | 0.2s | fade out + move down |
| `--page-transition-in` | 0.35s | fade in + rise up |

Reduced motion: fades only, no movement.

---

## Survey Started

Starting the survey from the home page: Get started (under the welcome text) or the
Next arrow shows the first question panel and swaps the home furniture for the question
furniture, all within `home.html`.

```html
<!-- Start controls - data-home-begin is the script hook -->
<button class="btn btn-primary-brand btn-with-icon" type="button" data-home-begin>
  Get started <span class="icon icon-sm" aria-hidden="true">…</span>
</button>
<a class="icon-btn icon-btn-brand-primary icon-btn-sm btn-nav has-tooltip"
  href="#" data-home-begin aria-describedby="tip-next">…</a>

<!-- In the bottom nav, alongside the switch nav -->
<div class="progress-indicator hidden-until-started">…</div>
<a class="icon-btn icon-btn-secondary icon-btn-sm has-tooltip hidden-until-started" …>Help</a>
```

- `.survey-started` - on `<body>` once the survey has started. `scripts/home.js` adds it
  and moves `.home-panel--active` to `#home-panel-question`. It fades out the switch nav
  (lifted out of the flow and pinned in place while it fades)
- `.hidden-until-started` - not shown on the home screens. Under `.survey-started` it
  appears and fades in after `--page-transition-out`, so it arrives as the switch nav
  leaves. On the progress indicator and the Help button
- `data-home-begin` - marks a control that starts the survey. Behaviour hook only, no styles

The question panel is the same markup as `grids-image-full-width.html`, so `home.html`
also loads `input-styles.css` and `scripts/grids-scripts.js`. Back stays disabled; there
is no way back to the home screens once started.

---

## Tooltip

```html
<button class="icon-btn has-tooltip" aria-describedby="tip-x">
  …
  <span class="tooltip" role="tooltip" id="tip-x">Label</span>
</button>
```

CSS-only - revealed on `:hover` and `:focus-visible` of `.has-tooltip`. No JavaScript.

`.tooltip--below` puts it under the button with the caret pointing up, for a button
too close to the top of a clipping container (e.g. the Dropper header strip).

---

## Progress Bar

Overall survey completion, shown at the left of the bottom nav. Distinct from the
Step Progress Dots, which track cards within a single question.

```html
<div class="progress-indicator">
  <div class="progress-bar">
    <span class="progress" style="width: 50%"></span>
  </div>
  <p class="label">50%</p>
</div>
```

Set the fill percentage inline on `.progress` and repeat it as text in `.label`.

---

## Timer

Time left on a timed question. Defined in `styles.css`. Max width 420px; the track
stretches to fill.

```html
<div class="timer timer--running" role="timer" aria-label="Time remaining" style="--timer-duration: 30s;">
  <span class="timer__icon" aria-hidden="true"><!-- stopwatch SVG, 16px --></span>
  <div class="timer__track">
    <span class="timer__fill"></span>
  </div>
</div>
```

- **Static:** leave off `.timer--running` and set the fill's inline width to the time
  remaining (`style="width: 30%"`)
- **Counting down:** `.timer--running` runs the fill from 100% to 0% over
  `--timer-duration` in CSS, with no JavaScript. Set `animation-play-state: paused` on
  `.timer__fill` to pause it

### Timer Circle

Compact version: the stopwatch in a 34px circle, with a blue ring over the grey border
that empties clockwise from 12 o'clock.

```html
<div class="timer-circle timer-circle--running" role="timer" aria-label="Time remaining" style="--timer-duration: 30s;">
  <span class="timer-circle__icon" aria-hidden="true"><!-- stopwatch SVG, 16px --></span>
  <svg class="timer-circle__ring" width="34" height="34" viewBox="0 0 34 34" aria-hidden="true">
    <circle class="timer-circle__fill" cx="17" cy="17" r="16" pathLength="100" />
  </svg>
</div>
```

- **Static:** leave off `--running` and set `--timer-remaining` (0-100) on `.timer-circle`
- **Counting down:** `.timer-circle--running` with `--timer-duration`, same as the bar
- **Time up:** `.timer-circle--expired` hides the fill. The ring has round ends, so at
  zero it would otherwise leave a dot at 12 o'clock
- `pathLength="100"` on the `<circle>` is what lets the dash values read as percentages;
  keep it

### Timer Countdown

The Timer Circle with the time left written beside it ("Time Remaining: 00:60").

```html
<div class="timer-countdown" role="timer" aria-label="Time remaining">
  <div class="timer-circle" style="--timer-remaining: 75;"><!-- icon + ring, as above --></div>
  <p class="timer-countdown__text">
    <span class="timer-countdown__label">Time Remaining:</span>
    <time class="timer-countdown__time" datetime="PT60S">00:60</time>
  </p>
</div>
```

- `.timer-countdown` - `--surface-secondary` box, 1px `--border-primary` border,
  `--radius-m` corners, 8px / 16px / 8px / 12px padding, 8px gap. Sized to its content
- `.timer-countdown--brand` - `--surface-brand-muted` with a `--blu-20` border (Figma's
  "border-primary-brand", not yet a semantic token)
- `.timer-countdown__text` - Inter Medium, `--p-size-small`, `-0.02em`, 4px between
  label and time. Each part is trimmed to cap height, as the progress bar % label
- `.timer-countdown__time` - tabular figures, so the box keeps its width as the time ticks
- The outer box carries `role="timer"`; the circle inside has no role of its own. It can
  be static or `.timer-circle--running`. The host app updates the time text and `datetime`

---

## Hard Rules

- **Flexbox only** - CSS Grid is never used anywhere in this project
- **No frameworks** - vanilla HTML, CSS, JS
- **Inline SVGs** for all icons and logos
- **HTML comments** must label every major section and component
- **Semantic, descriptive class names** - these are read by developers unfamiliar with the codebase
- **BEM-style modifiers** with `--` (e.g. `.grid-group--col`, `.form-field--invalid`)
