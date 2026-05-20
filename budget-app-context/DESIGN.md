---
version: 1.0
name: Budget-App-design-system
description: A personal/family budget app design system. Hebrew-RTL first, mobile-first, lime-brand fintech aesthetic adapted from Wise — sage-tinted canvas with vivid lime CTAs, warm-ink typography on Heebo, and a deliberate hybrid where purple marks "AI doing something for you" and lime marks "you doing an action". Built around grouped expense rows, hero KPI cards, collapsible drill-downs, and a chat-led AI sidebar (KASPI).

colors:
  # Brand & action (Wise-inspired)
  brand: "#9fe870"
  brand-pale: "#e2f6d5"
  on-brand: "#0e0f0c"

  # AI marker — kept distinct from brand because Claude/Anthropic feature signal
  ai-accent: "#7c3aed"           # light theme
  ai-accent-dark: "#a78bfa"      # dark theme

  # Surfaces — two-tier (canvas + cards)
  bg-light: "#e8ebe6"            # sage canvas (light theme page bg)
  bg2-light: "#ffffff"           # white cards
  bg3-light: "#f1f3f0"           # sage-tinted controls
  bg4-light: "#e0e4dc"           # sage-tinted hover

  bg-dark: "#0e0f0c"             # warm ink (dark theme page bg)
  bg2-dark: "#1a1b17"            # warm-slate cards
  bg3-dark: "#22241f"            # warm-slate controls
  bg4-dark: "#2c2e28"            # warm-slate hover

  # Text
  ink: "#0e0f0c"                 # primary light
  body: "#454745"                # secondary light
  mute: "#868685"                # tertiary light
  cream: "#f0ece4"               # primary dark (warm white)
  cream-mute: "#9b988f"          # secondary dark

  # Semantic (income/expense semantics — never repurpose brand for these)
  positive: "#2ead4b"            # income, success
  negative: "#d03238"            # expense, error
  warning: "#c79100"             # alerts (light) / "#f5c842" (dark)
  info: "#2563eb"                # neutral info (light) / "#4d9fff" (dark)
  gold: "#c79100"                # savings, achievements

typography:
  font-family: '"Heebo", system-ui, sans-serif'   # Hebrew-first, no exceptions
  # Display
  hero-amount: { size: 28px, weight: 700, line: 1.2 }     # primary KPI
  hero-amount-mobile: { size: 24px, weight: 700, line: 1.2 }
  section-title: { size: 16px, weight: 700, line: 1.3 }
  card-title: { size: 14px, weight: 600, line: 1.3 }
  # Body
  body-default: { size: 13px, weight: 400, line: 1.5 }
  body-strong: { size: 13px, weight: 600, line: 1.5 }
  caption: { size: 11px, weight: 400, line: 1.4 }
  micro: { size: 10px, weight: 400, line: 1.3 }     # badges, counts
  # Numeric (financial data — use tabular numbers)
  amount-table: { size: 15px, weight: 700, features: "'tnum'" }
  amount-mobile: { size: 13px, weight: 600, features: "'tnum'" }

rounded:
  sm: 8px                # legacy small UI (avoid for new components)
  md: 12px               # form inputs
  lg: 20px               # cards (.chart-card)
  xl: 24px               # buttons (.btn-primary), modals, hero-card — SIGNATURE
  pill: 9999px           # toggle pills, chevron buttons

spacing:
  xxs: 2px
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  2xl: 24px
  3xl: 32px

components:
  btn-primary:
    backgroundColor: "{colors.brand}"
    textColor: "{colors.on-brand}"
    rounded: "{rounded.xl}"
    padding: "11px 20px"
    typography: "{typography.body-strong}"
    hover: "background:#cdffad"
  btn-ai:
    backgroundColor: "{colors.ai-accent}"
    textColor: "#ffffff"
    rounded: "{rounded.xl}"
    padding: "7px 14px"
    typography: "{typography.body-strong}"
    indicator: "✨ prefix required"
  hero-card:
    backgroundColor: "{colors.bg2-light}"
    rounded: "{rounded.xl}"
    padding: "22px 24px"     # desktop
    padding-mobile: "18px 16px"
    shadow: "shadow-hero"
    border: "1px solid var(--border)"
  chart-card:
    backgroundColor: "{colors.bg2-light}"
    rounded: "{rounded.lg}"
    padding: "18px"
    shadow: "shadow-card"
  form-input:
    backgroundColor: "{colors.bg3-light}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "10px 12px"
    typography: "{typography.body-default}"
  badge:
    rounded: "{rounded.pill}"
    padding: "2px 8px"
    typography: "{typography.micro}"
  tx-card-mobile:                       # transaction shown as card on mobile
    backgroundColor: "{colors.bg2-light}"
    rounded: 10px                       # tighter than .lg — mobile density
    padding: "7px 11px"
    margin-bottom: 6px
  group-row:                            # expense grouped row (custom 2-line layout)
    structure: "single TD colspan=7 with internal flex"
    line1: "chevron + brand name (flex:1) + amount (flex:0)"
    line2: "count · category badge · date range (smaller, gray)"


## Overview

The Budget App is a personal/family financial tracker for Hebrew-speaking users in Israel. It reads bank statements (Discount, Hapoalim, Isracard, MAX, CAL), categorizes 1500+ transactions, projects 12-month cashflow, and surfaces "what changes in June 2026 when Naomi's salary ends" — the central financial scenario the family is navigating.

Visually, the app borrows Wise's friendly-fintech aesthetic: sage-tinted canvas, white cards, generous 24px corners, vivid lime CTA pill. But it deviates from Wise in three places that matter:

1. **Heebo, not Wise Sans.** Hebrew is the primary language. No Latin display face works for RTL Hebrew text; Heebo is the right answer.
2. **Hybrid accent — purple alongside lime.** Wise rules say "one brand color." We violate this deliberately: lime (`{colors.brand}`) for primary actions ("Add", "Save", "Download"), purple (`{colors.ai-accent}`) for AI-initiated features ("✨ Auto-suggest budgets", "✨ Categorize with AI"). The split is semantic, not stylistic: it tells the user **who** is acting (you vs the AI).
3. **Mobile-first, tx-cards layout.** Every table on mobile flips into a card-per-row view (`<table class="tx-table tx-cards">` with flex internals). This is the foundation pattern — break it and the whole app falls apart on phones.

**Key characteristics:**
- A single lime brand color `{colors.brand}` (`#9fe870`) for every primary user action
- One justified secondary: `{colors.ai-accent}` for AI features only, always paired with `✨` prefix in the label
- `{rounded.xl}` 24px is the signature radius — buttons, modals, hero-card
- Sage-tinted canvas `{colors.bg-light}` (`#e8ebe6`) with white card surfaces — the friendly fintech mood
- Heebo font throughout (Hebrew-compatible, free, RTL-tested)
- Mobile-first table → card transformation via `.tx-cards` class
- Hero card pattern for KPIs: large number, color-coded (green positive, red negative)
- Collapsible drill-downs (chevron toggles) for secondary info — every section that takes >150px collapses


## Colors

### Brand & Action
- **Lime brand** (`{colors.brand}` — `#9fe870`): The single primary CTA. "Add transaction", "Save", "Download", "Apply" — anything the user initiates.
- **Lime hover** (`#cdffad`): Lighter brand for hover/active state.
- **On-brand** (`{colors.on-brand}` — `#0e0f0c`): Dark text that goes on top of lime. Lime is bright; only dark text reads cleanly on it.
- **Brand pale** (`{colors.brand-pale}` — `#e2f6d5`): Lightest lime tint for soft surface fills, AI suggestion preview backgrounds, success toast backgrounds.

### AI marker (justified exception to "one brand")
- **AI purple light** (`#7c3aed`) / **AI purple dark** (`#a78bfa`): Reserved for buttons that trigger AI work. Always paired with `✨` icon in the label. Examples: "✨ הגדר תקציבים אוטומטית", "✨ הפק כללים", "🤖 קטלג עם AI".
- **AI purple bg** (`rgba(124,58,237,.08)`): Soft purple wash behind AI-suggested content (review modals, audit results).

### Surfaces (light theme — primary mode)
- **Sage canvas** (`{colors.bg-light}` — `#e8ebe6`): The page background. Defining brand mood.
- **White card** (`{colors.bg2-light}` — `#ffffff`): All cards (hero, chart, modal) sit on white. Surface contrast carries elevation.
- **Sage control** (`{colors.bg3-light}` — `#f1f3f0`): Form inputs, dropdowns, subtle interactive elements.
- **Sage hover** (`{colors.bg4-light}` — `#e0e4dc`): Hover/active states on sage controls.

### Surfaces (dark theme — warm ink, not navy)
- **Warm ink canvas** (`{colors.bg-dark}` — `#0e0f0c`): Page bg. Borrowed from Wise's `card-feature-dark` token — warm near-black, not cool navy.
- **Warm slate card** (`#1a1b17`): Cards.
- **Warm slate control** (`#22241f`): Inputs.

### Text
- **Ink** (`{colors.ink}` — `#0e0f0c`): Default text/headings on light theme. Near-black with olive warmth.
- **Body** (`{colors.body}` — `#454745`): Secondary body. Subheadings, captions on light.
- **Mute** (`{colors.mute}` — `#868685`): Lowest-priority text — placeholder, fine print, group meta line.
- **Cream** (`{colors.cream}` — `#f0ece4`): Primary text on dark theme. Warm white, not blue-white.

### Semantic — never repurpose brand for these
- **Positive** (`{colors.positive}` — `#2ead4b`): Income, savings, success indicators, positive deltas. NEVER use brand lime for this — brand lime is reserved for CTAs.
- **Negative** (`{colors.negative}` — `#d03238`): Expenses, errors, negative deltas, destructive actions.
- **Warning** (`#c79100` light / `#f5c842` dark): Alerts ("June 2026 scenario"), cautions.
- **Info** (`#2563eb` light / `#4d9fff` dark): Neutral information, links, sync indicators.
- **Gold** (`#c79100`): Achievements, milestones, savings goals.

### Color rules
- Each transaction's category gets a stable color from a fixed palette (see `categoryColor()` in src/categories.js). Don't invent new category colors.
- Income → green family. Expense → red family. Investment → purple family. Subscription → gold family.
- Brand lime appears as CTA only — never as a positive indicator (despite being green) because it would create ambiguity with `{colors.positive}`.


## Typography

### Font Family
**Heebo** is the only typeface. It's loaded from Google Fonts at weights 400, 500, 600, 700. No display font alternative — Hebrew RTL renders correctly in Heebo and breaks in most Latin-only display faces.

```css
font-family: "Heebo", system-ui, sans-serif;
```

### Hierarchy

| Token | Size | Weight | Use |
|---|---|---|---|
| `hero-amount` | 28px / 24px mobile | 700 | The big KPI number in hero-card |
| `section-title` | 16px | 700 | Page-level h2 ("📊 לפי קטגוריה") |
| `card-title` | 14px | 600 | Chart-card titles |
| `body-default` | 13px | 400 | Default body text, tx descriptions |
| `body-strong` | 13px | 600 | Emphasized body (merchant names) |
| `caption` | 11px | 400 | Dates, metadata, secondary info |
| `micro` | 10px | 400 | Badges, counts |
| `amount-table` | 15px | 700 | Transaction amounts in tables |
| `amount-mobile` | 13px | 600 | Transaction amounts in mobile cards |

### Numeric data — always use tabular numbers
For amounts and counts, set `font-feature-settings: 'tnum'`. This locks every digit to the same width — column alignment in tables remains clean as numbers change.

### Hebrew weight choices
Heebo's `font-weight: 700` is the heaviest used. We never use 800/900 (Wise's signature weight) because Hebrew at extreme weights becomes hard to read at small sizes. Stick to 400 / 600 / 700.


## Layout

### RTL — non-negotiable
Every page has `dir="rtl"` (set on `<html>`). All horizontal layouts assume right-to-left:
- Sidebar is on the right (collapsible to the left on mobile)
- Number alignment uses `text-align: left` (which is the *content end* in RTL — i.e., the visual right edge)
- Icons that have left/right meaning (`←` / `→`, `⏪` / `⏩`) are flipped vs LTR conventions
- Test EVERY layout in `dir="rtl"` before shipping

### Mobile breakpoint
- **Desktop**: ≥769px — full sidebar, multi-column grids
- **Mobile**: ≤768px — collapsed sidebar, single column, tables become cards

The mobile breakpoint is `768px` and lives in `@media (max-width: 768px)`. Many CSS rules use this — don't change it without checking the cascade.

### Spacing rhythm
Base unit: **4px**. Common values: 4, 6, 8, 12, 16, 24, 32. Avoid arbitrary values (e.g., 7px, 13px) — they break the grid.

| Token | Value | Use |
|---|---|---|
| `xxs` | 2px | Inside badges |
| `xs` | 4px | Tight gaps |
| `sm` | 6px | Adjacent inline elements |
| `md` | 8px | Default gap between siblings |
| `lg` | 12px | Card internal section spacing |
| `xl` | 16px | Card padding (small cards) |
| `2xl` | 24px | Hero/modal padding |
| `3xl` | 32px | Page-level vertical breaks |

### Page structure
```
<main class="main">
  <div class="page" id="page-{name}">
    <div class="page-header">
      <div class="page-title">🏠 בוקר טוב</div>
      <!-- No subtitles — they were removed in v1779208473.
           Only exception: import page, where the subtitle IS the dropzone instruction. -->
    </div>
    [optional: hero-card]
    [optional: alerts widget]
    [chart-card sections]
    [table-card / .tx-table.tx-cards]
  </div>
</main>
```

### Max widths
- Main content area: full-width on mobile, `max-width: 1200px` centered on desktop
- Modals: `max-width: 600px`, full-width on mobile (`width: 90%`)
- Toasts: fixed-position, ~300px wide


## Elevation & Depth

Three shadow tokens. Don't introduce more:

```css
--shadow:        0 4px 16px rgba(15,17,12,.08)   /* generic elevated, light */
--shadow-card:   0 1px 3px  rgba(15,17,12,.05)   /* default card resting */
--shadow-hero:   0 6px 20px rgba(15,17,12,.10)   /* hero KPI card */
```

Dark theme uses heavier shadows (`rgba(0,0,0,.18-.30)`).

### Rules
- Cards at rest: `shadow-card` (subtle)
- Hero card: `shadow-hero` (lifted)
- Modal: heavy custom shadow `0 20px 50px rgba(0,0,0,.5)` (focal)
- Buttons: no shadow — they use color contrast and radius
- No multi-layer shadows, no inset shadows (except input focus rings via outline)


## Shapes

The radius scale is **mood-loading**. 24px corners are the brand's friendliness signature. Sharp corners (≤4px) make the UI feel financial/severe — avoid unless you're showing something serious.

| Token | Value | Use |
|---|---|---|
| `rounded.sm` | 8px | Legacy small UI. Avoid in new components. |
| `rounded.md` | 12px | Form inputs, dropdowns |
| `rounded.lg` | 20px | Chart-cards |
| `rounded.xl` | 24px | **Signature** — buttons, modals, hero-card |
| `rounded.pill` | 9999px | Toggle pills (sort dropdown, mode toggles) |

### Rules
- Buttons → `xl` (pill-rectangle). Never sharp.
- Cards → `lg` (chart-card) or `xl` (hero/modal). Never less than `lg`.
- Inputs → `md`. Just enough roundness to feel soft.
- Badges → `pill`. Always full pill, never radius.


## Components

### `btn-primary` — Primary user action
```html
<button class="btn-primary">הוסף עסקה</button>
```
- Background: `{colors.brand}` lime
- Text: `{colors.on-brand}` dark
- Radius: `{rounded.xl}` 24px
- Hover: `#cdffad`

### `btn-ai` — AI feature trigger
Use only when AI is doing the work. Always prefix label with `✨` (or `🤖` for explicit AI tools).
```html
<button class="btn-primary" style="background:var(--purple);color:#fff">
  ✨ הפק כללים אוטומטית מהנתונים
</button>
```
- Background: `{colors.ai-accent}` purple
- Text: `#ffffff`
- Same radius as btn-primary

### `hero-card` — Big KPI display
The dashboard's primary surface. Big number, color-coded, optional secondary breakdown.
```html
<div class="hero-card">
  <div style="font-size:28px;font-weight:700;color:var(--green)">+₪7,250</div>
  <div style="color:var(--text2)">חודש מאי — הכנסה מינוס הוצאה</div>
</div>
```

### `chart-card` — Sectioned content
```html
<div class="chart-card">
  <div class="chart-title">📊 לפי קטגוריה</div>
  <!-- content -->
</div>
```

### `tx-card-mobile` — Transaction on mobile (table-as-cards)
This is the foundation pattern. On desktop the `<table class="tx-table tx-cards">` renders as a table. On mobile (`@media max-width:768px`), CSS transforms each `<tr>` into a flex card.

```css
table.tx-cards > tbody > tr {
  display: flex !important;
  flex-wrap: wrap;
  background: var(--bg2);
  border-radius: 10px;
  padding: 7px 11px;
  margin-bottom: 6px;
}
```

Each `<td>` has a `data-cell="<name>"` attribute that controls its order via CSS `order:`:
- `data-cell="checkbox"` → order 0
- `data-cell="desc"` → order 1 (flex:1, takes available space)
- `data-cell="amount"` → order 2
- `data-cell="date"` → order 3 (wraps to row 2)
- `data-cell="category"` → order 4
- `data-cell="payment"` → order 5

### `group-row` — Aggregated expense (custom 2-line layout)
When `exp_grouping_mode === "grouped"`, expense rows are grouped by merchant. The header is rendered with a CUSTOM layout that overrides `tx-cards` flex:
- `<tr class="exp-group-row">` with single `<td colspan="7">`
- CSS forces `display:block` on this row, so internal flex controls everything
- Line 1: chevron + brand name (flex:1) + amount (flex:0)
- Line 2: smaller meta (count · category badge · date range)

When the user clicks the row, child rows (`tr.exp-group-child`) toggle visibility via a `collapsed` class. The class is required because the default tx-cards CSS has `display:flex !important` which beats inline `display:none`.

### Drill-down chevron (collapsible section)
Used for "by category" lists, "by source" lists, forecast assumptions, dashboard chart.
```html
<div onclick="toggleX()" style="cursor:pointer;display:flex;justify-content:space-between">
  <div class="chart-title">📊 כותרת</div>
  <span class="chevron" style="transition:transform .2s">▾</span>
</div>
<div id="x-body" style="display:none">...</div>
```
State persisted in `localStorage` (key like `exp_cat_open`, `forecast_assumptions_open`).

### Sort dropdown
```html
<select onchange="setXSort(this.value)">
  <option value="date-desc">📅 חדש→ישן</option>
  <option value="date-asc">📅 ישן→חדש</option>
  <option value="amount-desc">💰 גבוה→נמוך</option>
  <option value="amount-asc">💰 נמוך→גבוה</option>
</select>
```
Backed by `sortState[tableId] = {key, dir}` and `applySorting(list, tableId, defaultSort)`.


## AI feature treatment

This app uses Claude Haiku heavily (categorization, merchant tagging, budget suggestions, rule extraction). Every AI feature follows a consistent visual pattern:

1. **Trigger button** uses purple background + `✨` (or `🤖`) prefix.
2. **Review modal** (the AI suggestions await user confirmation) uses:
   - Header: "✨ AI הציע..." (AI suggested...) — purple text
   - Each suggestion: original text, suggested category, confidence (color-coded), reason — see `claude-haiku-categorizer` skill
   - Per-row checkbox + dropdown override
   - Action row: "סמן הכל", "החל מסומנים", "חפש מחדש"
3. **AI-applied content** retains a `_aiApplied: true` flag and shows a small `✨` badge in the relevant row.
4. **AI errors** use the same toast pattern as user errors but with purple `[AI]` prefix.

Color rules:
- AI background gradient: `linear-gradient(135deg, rgba(124,58,237,0.12), rgba(91,107,255,0.06))`
- AI border: `1px solid rgba(124,58,237,0.3)`
- AI text: `var(--purple)` / `var(--accent)`


## Density patterns

Mobile has limited vertical space. We optimize for content visibility:

- **No page subtitles** (removed in v1779208473). Page title alone.
- **Tight card padding**: 7px vertical on mobile tx-cards (down from 10px in early versions).
- **Compact margins**: 6px between cards (down from 8px).
- **Collapsible drill-downs** for everything ≥150px in height (category lists, forecast assumptions, dashboard chart, by-source breakdown).
- **Hide-when-empty**: cards that have no data (`espp.length === 0`) hide entirely, not show "אין נתונים".

The target: any screen should fit at least 5 transactions or 3 cards. Test on iPhone SE width (375px).


## Do's and Don'ts

### Do
- Reserve `{colors.brand}` lime for primary user actions only. Every "add", "save", "download" CTA gets the lime pill.
- Use `{colors.ai-accent}` purple only with `✨` prefix. The pairing tells users "this is AI-initiated."
- Set hero amounts at `28px / 700` (desktop) or `24px / 700` (mobile). Color-code: green positive, red negative.
- Use `{rounded.xl}` 24px on buttons and modals. The radius is the brand's friendliness.
- Use `tx-table tx-cards` for any transaction list. The mobile card flip is the pattern.
- Persist UI state (collapsed/expanded sections, sort, grouping mode) in `localStorage`. Users expect to find the app the way they left it.
- Strip Hebrew payment prefixes (`תש . נייד`, `ה . קבע`, `מ. `) before displaying merchant names. Use `getMerchantKey()` from src/renderers.js.
- Use tabular numbers (`font-feature-settings: 'tnum'`) for ALL amounts. Column alignment matters.
- Test in RTL. Always.

### Don't
- Don't use brand lime for "positive" status indicators. That's `{colors.positive}` (#2ead4b). Lime is reserved for CTAs.
- Don't introduce a third accent color. Lime + purple is the full palette.
- Don't add page subtitles. We removed them.
- Don't use `display:none` inline on `tx-cards` children — the mobile CSS has `display:flex !important`. Use a `.collapsed` class with `display:none !important` instead.
- Don't write `display:block` rows inside `tx-cards` unless you override `display:flex` with `!important` first (see `tr.exp-group-row`).
- Don't pair purple with `✨` in user actions, or lime in AI actions. The pairing is the language.
- Don't use heavy weights (800/900) — Heebo doesn't have them stable and Hebrew at extreme weight reads poorly.
- Don't introduce sharp corners (≤4px) on cards or buttons. The brand reads as friendly fintech, not severe banking.
- Don't reuse `currentFilter` for multiple filter dimensions. The transactions page filter is type+payment+category+search — split state cleanly, sync dropdowns via `setF()`.
- Don't break the mobile breakpoint (`768px`). Many rules cascade from it.


## File locations (for future Claude sessions)

- `index.html` — main HTML + CSS variables + page templates
- `worker.js` — Cloudflare Worker (KV sync, AI proxy, OCR)
- `src/renderers.js` — page renderers, group row, table sort
- `src/imports.js` — bank statement parsers, lazy XLSX/PDF loaders
- `src/kaspi.js` — AI chat agent (KASPI), streaming, tool calls
- `src/sync.js` — Cloudflare KV upload/download
- `src/modals.js` — recategorize, conflict, AI review modals
- `src/categories.js` — category definitions, colors, rules
- `src/utils.js` — fmt(), fmtDate(), DOM helpers
- `scripts/deploy.py` — `python3 scripts/deploy.py` deploys via `wrangler`
- `design-refs/wise-DESIGN.md` — the Wise reference this design system is based on
- `DESIGN.md` — this file


## Version history

- **v1.0** (2026-05-20): Initial design system documenting Wise-inspired color migration (lime brand, sage canvas, warm-ink dark, 24px signature radius) and the hybrid AI-purple/action-lime semantic split.
