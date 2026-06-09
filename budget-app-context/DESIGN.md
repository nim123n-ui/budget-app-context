---
version: 1.4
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

This is enforced app-wide: as of v1.2 there are **zero** `font-weight:800` occurrences in the codebase. An early KPI-strip pattern used 800 across 5 pages + the dashboard `.hero-metric-val`; all 16 were aligned to 700. If you copy a KPI strip, it must read 700. Grep `font-weight:800` should always return nothing.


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

### `compact-card` — Non-transaction tables as 2-line cards (v1.2)
For data tables that are NOT transaction lists (subscriptions, import history) but still need a tight mobile card. Any `tx-table` *without* `tx-cards` falls back to a generic mobile rule (`table.tx-table:not(.tx-cards)`) that turns every `<td>` into its own stacked line — fine for 2-3 columns, but a 6-8 column table becomes a tall card with wasted vertical space. The fix is the same data-cell flex pattern as `tx-cards`, customized per table.

Pattern (see `subs-cards` and `import-cards` in index.html):
- Give the table an extra class: `<table class="tx-table subs-cards">` (or `import-cards`).
- Add `data-cell="<name>"` to each `<td>` with names specific to that table.
- Add a mobile CSS block with the SAME specificity as the generic fallback (`table.tx-table.subs-cards > tbody > tr`), declared LATER so it wins by source order. Make the row `display:flex; flex-wrap:wrap`, the tds `display:block`.
- Layout convention: the **name/title cell** gets `flex:1 1 auto` (fills line 1, pushing everything else to wrap), the **primary amount** sits beside it on line 1, and all remaining meta cells wrap to line 2. The action button (🗑️/↶) gets `margin-inline-start:auto` to sit at the far end of line 2.
- Mobile-only clarifying suffixes via CSS `::after` (e.g., `/ח'`, `/שנה`, ` יובאו`) — keeps desktop columns clean while disambiguating stacked amounts on mobile.
- Empty cells: render an empty string (not "0") for zero-value optional cells, and add `td:empty { display:none }` so they vanish on mobile instead of adding noise.

```css
table.tx-table.subs-cards > tbody > tr { display:flex; flex-wrap:wrap; align-items:center; column-gap:8px; row-gap:3px; padding:8px 12px; }
table.tx-table.subs-cards > tbody > tr > td { display:block; padding:0; border:none; font-size:12px; }
table.tx-table.subs-cards td[data-cell="name"] { order:1; flex:1 1 auto; font-weight:700; font-size:14px; }
table.tx-table.subs-cards td[data-cell="act"]  { order:6; flex:0 0 auto; margin-inline-start:auto; }
```

A full-width header row inside such a table (e.g. the "removed items" divider with `colspan`) needs `display:block` restored: `table.tx-table.subs-cards > tbody > tr.subs-excl-header { display:block }`.

### Drill-down chevron (collapsible section)
Used for "by category" lists, "by source" lists, dashboard chart, and any secondary/reference block.
```html
<div onclick="toggleX()" style="cursor:pointer;display:flex;justify-content:space-between">
  <div class="chart-title">📊 כותרת</div>
  <span class="chevron" style="transition:transform .2s">▾</span>
</div>
<div id="x-body" style="display:none">...</div>
```
State persisted in `localStorage` (keys like `exp_cat_open`, `subs_excluded_open`, `import_formats_open`, `import_hist_open`). For sections whose HTML is static (not re-rendered), restore the saved open/closed state when the page is shown — don't rely on the inline `display` alone.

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

### `settings-row` — menu row (v1.3)
A tappable navigation/action row used on the Settings page. Icon + label + left chevron (`‹`, points to content-end in RTL = "go in"). Rows stack inside a `chart-card` with `padding:8px 0` and divide via top-borders.
```html
<a onclick="goTo('rules')" class="settings-row"><span class="nav-icon">🏷️</span><span style="flex:1">כללי קטלוג</span><span class="settings-arrow">‹</span></a>
```
CSS lives at GLOBAL scope (NOT inside `@media`). `.settings-row{display:flex;align-items:center;gap:12px;padding:13px 18px;border-top:1px solid var(--border)}`, `:first-of-type{border-top:none}`, hover → `var(--bg3)`.

### `theme-seg` — segmented control (v1.3)
A 3-way pill segment for mutually-exclusive choices (used by the theme picker: בהיר/כהה/אוטומטי). Track is `var(--bg3)`, the active option lifts to `var(--bg2)` + `shadow-card`. Active class toggled in JS (`theme-opt-on`).
```html
<div class="theme-seg">
  <button id="theme-opt-light" class="theme-opt" onclick="setThemeMode('light')">☀️ בהיר</button>
  <button id="theme-opt-dark"  class="theme-opt" onclick="setThemeMode('dark')">🌙 כהה</button>
  <button id="theme-opt-auto"  class="theme-opt" onclick="setThemeMode('auto')">🌓 אוטומטי</button>
</div>
```

### `goal-card` — runway goal tracker (v1.3)
The safety-cushion goal on the scenarios page. Sits between the runway hero and the assets manager; renders only when `monthlyDeficit > 0 && totalAvail > 0`. Components: month chips (`goal-chip`, lime when active — these ARE a primary user action so lime is correct), a progress bar colored by urgency (red <60% · orange · green when reached), an available/required readout, and a gap line.

When NOT reached, ends with a purple `✨ איך לסגור את הפער?` button — an AI action that injects the LIVE numbers (goal months, monthly deficit, available, gap) into a KASPI prompt asking for a concrete, staged plan. This is the canonical pattern for "AI tied to a live metric": compute the numbers in the renderer, embed them in the question string, hand to `kaspiAskAboutAlert(q)`. State key: `budget_runway_goal` (months, default 12).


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
- **Collapsible drill-downs** for everything ≥150px in height (category lists, dashboard chart, by-source breakdown, investment by-type, ESPP detail).
- **Collapse secondary/reference content by default.** On low-traffic pages especially, anything that isn't the page's primary job starts collapsed: supported-formats reference and import history (import page), the "removed items" list (subscriptions). The headline/primary action stays open; reference and logs collapse. Show a one-line summary in the collapsed header (e.g. `📜 היסטוריה · N ייבואים · X עסקאות`) so the section is useful without expanding.
- **Hide-when-empty**: cards that have no data (`espp.length === 0`) hide entirely, not show "אין נתונים". Zero-value optional table cells render empty + `td:empty{display:none}`, not "0".

The target: any screen should fit at least 5 transactions or 3 cards. Test on iPhone SE width (375px).


## Interaction patterns

These rules cover *behavioral* UX — how the app responds to user actions. They were earned through bugs, not theory.

### Defaults for bulk and destructive actions
- Bulk actions affecting multiple items (bulk re-categorize, mass delete, multi-merchant tag) default to **opt-in**: checkboxes start UNCHECKED. The user explicitly selects what to affect. A "סמן הכל" link provides the opt-out path for users who want broad coverage.
- Rationale: silent mass-mutation is the worst UX failure mode. 63 accidental re-categorizations is far worse than 63 manual ticks. If the user's intent was "change just this one," default-checked betrays that intent.
- Reverted from v1.0 implicit default: the bulk re-categorize modal pre-checked all 63 similar transactions. Users reported confusion. v1779295189 made everything opt-in.

### Persistence after data mutations
- ANY mutation to `txs` (category, `_merchantTag`, `expenseType`, etc.) MUST trigger BOTH:
  1. `persistOverrides()` — covers category and expenseType in the dedicated `budget_overrides` store
  2. `localStorage.setItem("budget_imports", JSON.stringify(txs))` — covers everything else (full tx state)
- Rationale: auto-sync can overwrite `budget_overrides` with a stale cloud version before the latest local change has been uploaded. Updating `budget_imports` in the same tick gives a defensive source-of-truth that survives sync race conditions. Verified bug → fix sequence: v1779294600 (merchant tag), v1779296211 (category change via applyRecat).
- Apply this to every code path that mutates txs, including undo handlers.

### Toast on every state change
- Single-item changes get an undo toast.
- Bulk changes get a count-based confirmation toast.
- ANY user action that mutates state without a toast = the user has no feedback, no way to undo, no proof the action happened. That's a bug, not a stylistic choice.
- The "ביטול" path on the bulk-recat modal previously closed silently; v1779295189 added a confirmation toast so users know the original single-item change still applied.


## Navigation & information architecture (v1.3)

Three distinct kinds of destinations, kept separate so the sidebar stays a clean "where do I go" list:

1. **Pages you navigate to** → the sidebar. Primary (always visible): לוח בקרה · הוצאות · הכנסות · תקציבים · כל העסקאות. Secondary (under the collapsible **"עוד"**): השקעות · תרחישים · מנויים · הוסף · ייבוא קבצים — five nav pages, nothing else.
2. **Configuration & maintenance** → the **⚙️ Settings page** (`page-settings`), reached via a permanent gear icon in the sidebar header next to the theme toggle (NOT a nav item). Settings centralizes: theme picker, calculator defaults (prime/margin/return), and `settings-row` links to כללי קטלוג, פריטים שנמחקו, איך זה עובד, and the data page.
3. **Data entry** → ייבוא stays in the sidebar (it feeds the app — never bury it).

Sync/backup/reset live on their OWN page (`page-data`, "☁️ סנכרון וגיבוי"), reached from a Settings row — NOT at the bottom of the import page (they are data management, not part of the import flow).

**Nav mechanics that bite:** `goTo()` highlights the active link via a hardcoded index map (`idx[page] → nav a` position). Removing/reordering any sidebar `<a>` shifts the indices — update the map. Items reached via gear/settings rows (settings, data, rules) are deliberately absent from the map (no nav highlight, `links[undefined]` is a safe no-op). `secondaryPages` (auto-opens "עוד") must list ONLY items actually inside "עוד".

## Theme modes — light / dark / auto (v1.3)

`localStorage.budget_theme` stores the **mode**: `"light" | "dark" | "auto"`. Keep mode and *effective* theme separate: `_resolveTheme(mode)` maps `auto` → the OS `prefers-color-scheme`, else returns the explicit value. `applyTheme(mode)` stores the mode, sets `data-theme` to the resolved value, updates the header icon + the settings segment highlight, and re-renders charts (they cache colors at draw time).

- The header `🌓` is a quick toggle → sets an EXPLICIT light/dark (leaves auto). The 3-way picker in Settings is where `auto` is chosen.
- **iOS footgun:** Safari often does NOT fire the `matchMedia('change')` event when the OS theme changes (especially via Control Center / PWA). It DOES report the new value on the next read. So in `auto`, re-resolve on `visibilitychange` + `focus` + `pageshow`, not only on the `change` event. Without this, iOS users see the theme "stick" until reload.


## Help & onboarding system (v1.4)

Three NON-overlapping layers, each with a distinct job:

1. **Onboarding slideshow** (`obShow`, the `#onboarding` overlay) — a 4-step animated intro (welcome → import → ✨ AI categorize → track). Auto-shows once on first use (`budget_onboarded` flag), and is replayable as "▶️ סיור באפליקציה" from Settings + the help page. This IS the guided tour — animated, RTL, swipe-able.
2. **In-app help page** (`page-help`, reached via Settings → "❓ מדריך ושאלות נפוצות") — a reference: the 4-step path with in-app nav buttons (`goTo('import')`, `goTo('dashboard')`) + a collapsible FAQ (`help-faq` = styled `<details>`). Beginner-oriented, warm tone.
3. **External guide** (`madrich-naomi.html`, a standalone deliverable) — same content/tone as the help page, mirrors the app's look (sage/lime/Heebo) so it's recognizable, with `https://budget.nim123n.workers.dev/` links. For sending via WhatsApp / saving as PDF to a brand-new user.

`help-faq` component: a `<details>` with `summary` (flex, label + rotating `‹`/chevron) and `.ans`. Group several inside one `chart-card`, divided by top-borders.

**Lesson — don't stack overlapping "tours."** v1.3 added an *interactive product tour* (spotlight + arrows pointing at live elements, `tourStart`). It was removed in v1.4 because (a) it overlapped conceptually with the onboarding slideshow — two things both called "סיור" confused the user, and (b) on mobile it had to open the hidden sidebar to point at nav items, which is fragile and clunky (the council flagged this risk up front). Takeaway: the onboarding slideshow already serves as the tour; a DOM-pointing product tour is not worth its fragility for a mobile-first, two-user app. Prefer one clear path over clever-but-brittle layering.

## Do's and Don'ts

### Do
- Reserve `{colors.brand}` lime for primary user actions only. Every "add", "save", "download" CTA gets the lime pill.
- Use `{colors.ai-accent}` purple only with `✨` prefix. The pairing tells users "this is AI-initiated."
- Set hero amounts at `28px / 700` (desktop) or `24px / 700` (mobile). Color-code: green positive, red negative.
- Use `{rounded.xl}` 24px on buttons and modals. The radius is the brand's friendliness.
- Use `tx-table tx-cards` for any transaction list. The mobile card flip is the pattern.
- For non-transaction data tables (subscriptions, import history), use the `compact-card` pattern (extra class + `data-cell` + later-declared flex CSS) so they render as tight 2-line cards on mobile instead of the tall generic fallback.
- Collapse secondary and reference content by default (formats reference, history logs, removed-items lists), with a one-line summary in the collapsed header. Keep the primary action/headline open.
- Persist UI state (collapsed/expanded sections, sort, grouping mode) in `localStorage`. Users expect to find the app the way they left it.
- Strip Hebrew payment prefixes (`תש . נייד`, `ה . קבע`, `מ. `) before displaying merchant names. Use `getMerchantKey()` from src/renderers.js.
- Use tabular numbers (`font-feature-settings: 'tnum'`) for ALL amounts. Column alignment matters.
- Test in RTL. Always.
- Keep the sidebar a pure "where do I go" list. Settings/maintenance live behind the ⚙️ gear (header) → Settings page; data-management lives on its own `page-data`. Don't add config or maintenance items as sidebar nav links.
- Store theme as a MODE (`light`/`dark`/`auto`), resolve `auto` at runtime, and re-resolve on `visibilitychange`/`focus`/`pageshow` for iOS. Don't store only the effective theme — you lose "follow system".
- For "AI tied to a metric" (e.g. the runway-goal coach), compute the live numbers in the renderer, embed them in the question string, and hand to `kaspiAskAboutAlert(q)`. The AI trigger is purple + `✨`; the goal's month chips are lime (they're a user action).
- Keep help to the three non-overlapping layers (onboarding slideshow / in-app help page / external guide). Don't add a second "tour" — the onboarding IS the tour. A DOM-pointing product tour was tried (v1.3) and removed (v1.4) for being confusing + fragile on mobile.

### Don't
- Don't use brand lime for "positive" status indicators. That's `{colors.positive}` (#2ead4b). Lime is reserved for CTAs.
- Don't introduce a third accent color. Lime + purple is the full palette.
- Don't add page subtitles. We removed them.
- Don't use `display:none` inline on `tx-cards` children — the mobile CSS has `display:flex !important`. Use a `.collapsed` class with `display:none !important` instead.
- Don't write `display:block` rows inside `tx-cards` unless you override `display:flex` with `!important` first (see `tr.exp-group-row`).
- Don't pair purple with `✨` in user actions, or lime in AI actions. The pairing is the language.
- Don't use heavy weights (800/900) — Heebo doesn't have them stable and Hebrew at extreme weight reads poorly. `grep font-weight:800` must return nothing; KPI strips read 700.
- Don't introduce sharp corners (≤4px) on cards or buttons. The brand reads as friendly fintech, not severe banking.
- Don't reuse `currentFilter` for multiple filter dimensions. The transactions page filter is type+payment+category+search — split state cleanly, sync dropdowns via `setF()`.
- Don't break the mobile breakpoint (`768px`). Many rules cascade from it.
- Don't reorder or remove a sidebar `<a>` without updating the `goTo()` index map AND `secondaryPages`. Indices are positional; a silent shift mis-highlights nav. CSS for new always-on components (`.settings-row`, `.theme-seg`, `.goal-chip`) must sit at GLOBAL scope, never inside `@media(max-width:768px)` (recurring footgun).
- Don't leave a 6+ column data table as a bare `tx-table` on mobile — the generic `:not(.tx-cards)` fallback stacks every cell into a tall card. Use the `compact-card` pattern instead.
- Don't pre-check destructive bulk-action checkboxes. Default unchecked, opt-in only. See "Interaction patterns" for rationale.
- Don't mutate `txs` without persisting to BOTH `budget_overrides` (via `persistOverrides()`) AND `budget_imports` (via `localStorage.setItem`). Single-store writes lose data on sync races.
- Don't mutate state without a confirmation toast. Silent state changes break user trust.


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

- **v1.4** (2026-05-23): Documented the three-layer help system (onboarding slideshow / in-app `page-help` reference + `help-faq` / external `madrich-naomi.html` guide). Recorded the removal of the interactive product tour (`tourStart`) — overlapping "tour" naming + mobile fragility — as a "don't stack tours" lesson. Dead-code cleanup: removed 4 unused renderers (`renderTrendChart`/`renderPieChart`/`renderFVChart`/`renderPayList`, ~242 lines) and stale "moved to" comment stubs.

- **v1.3** (2026-05-23): Navigation IA overhaul — ⚙️ Settings page (`page-settings`) reached via a permanent header gear icon (not a nav item); sync/backup/reset moved out of the import page onto their own `page-data`; "עוד" slimmed to five nav pages. New components: `settings-row` (menu row), `theme-seg`/`theme-opt` (segmented control), `goal-card` (runway goal tracker). Theme system reworked to 3 modes (light/dark/**auto**) storing mode + runtime resolve, with the iOS `visibilitychange`/`focus`/`pageshow` re-resolve fallback documented. Runway goal tracker (month chips + progress + gap) and the "AI tied to a live metric" pattern (KASPI goal coach with embedded numbers). New localStorage keys: `budget_runway_goal`, `budget_theme` now stores a mode, `budget_prime`/`budget_keren_margin`/`budget_keren_return` editable in Settings.

- **v1.2** (2026-05-22): Added the `compact-card` pattern (subs-cards/import-cards) for non-transaction data tables — 2-line flex cards via data-cell, overriding the tall generic fallback. Documented collapse-secondary-by-default density rule (formats/history/removed-items collapse, summary in header). Hardened the Hebrew weight rule: zero `font-weight:800` app-wide (16 KPI/hero occurrences aligned to 700). Updated drill-down localStorage keys (forecast page removed; added subs_excluded_open, import_formats_open, import_hist_open). Matching Do's and Don'ts.
- **v1.1** (2026-05-20): Added "Interaction patterns" section codifying behavioral UX rules learned through bugs — default-unchecked for bulk actions, double-write persistence (budget_overrides + budget_imports), toast on every mutation. Added matching Don'ts.
- **v1.0** (2026-05-20): Initial design system documenting Wise-inspired color migration (lime brand, sage canvas, warm-ink dark, 24px signature radius) and the hybrid AI-purple/action-lime semantic split.
