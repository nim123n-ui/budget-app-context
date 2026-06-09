# KNOWLEDGE — Budget App engineering patterns

The durable knowledge for working on this app. Architecture, hard-won lessons, deploy mechanics, security model. Pair this with `CLAUDE.md` (entry point) + `DESIGN.md` (visual contract) + `HANDOFF.md` (current session state).

---

## What this app is

A private Hebrew/RTL family budget app at `https://budget.nim123n.workers.dev/`. Single-user/household (Nimrod + Naomi), gated by Cloudflare Access. Holds ~1500 real transactions from 3 Israeli banks (Discount/Hapoalim) and 8 credit cards (Isracard/MAX/CAL). The central scenario the app helps navigate: **Nimrod's own salary ends June 2026** — runway, forecasts, and the goal tracker exist for this.

---

## Stack

- **Frontend**: vanilla HTML + JS (no framework), CSS variables for theming, light/dark/auto theme
- **Backend**: Cloudflare Worker + KV (single household snapshot at key `household:budget`)
- **AI models**:
  - `claude-haiku-4-5-20251001` — categorization, audit batch
  - `claude-sonnet-4-6` — KASPI in-app chat agent (tool calls, streaming)
- **Hebrew-first**, RTL, mobile-first (768px breakpoint), Heebo font

---

## File map

```
/home/claude/deploy/
├── index.html              # main HTML + CSS vars + page templates (~5956 lines)
├── worker.js               # CF Worker (KV sync, AI proxy, allowlist) (~1490 lines)
├── DESIGN.md               # visual contract (v1.4) — colors, components, rules
├── CLAUDE.md               # 47-line bootstrap for new sessions
├── HANDOFF.md              # session-by-session state (what's next)
├── KNOWLEDGE.md            # this file — durable engineering patterns
├── src/
│   ├── renderers.js        # page renderers, group rows, table sort (~2854 lines)
│   ├── kaspi.js            # KASPI chat agent (streaming, tool calls)
│   ├── imports.js          # bank parsers (Discount/Hapoalim/Isracard/MAX/CAL)
│   ├── sync.js             # KV upload/download + 3-way merge
│   ├── modals.js           # recategorize, conflict, AI review modals
│   ├── categories.js       # categories + colors + rules
│   └── utils.js            # fmt(), fmtDate(), DOM helpers
├── scripts/deploy.py       # wrangler-based deploy
├── .backups/               # full_snapshot_*.tar.gz (keep newest 2)
└── .rollback_*.html        # per-edit rollbacks (prune to newest ~11)
```

---

## Deploy workflow

```bash
cd /home/claude/deploy

# GUARD: never proceed without index.html
[ -f index.html ] || { echo "❌ index.html missing"; exit 1; }

# Backup if making risky changes
cp index.html ".rollback_$(date +%Y-%m-%d_%H%M)_pre_X.html"

# Bump version string + deploy
python3 -c "
import re, time
s = open('index.html').read()
v = int(time.time())
s = re.sub(r'\[Budget App v\d+\]', f'[Budget App v{v}]', s)
open('index.html','w').write(s)
print('v' + str(v))"

export TOKEN="$BUDGET_DEPLOY_TOKEN"   # actual value in assistant memory
python3 scripts/deploy.py 2>&1 | tail -3   # → deployment_id + modified_on

# ALWAYS report the version vXXXXXXXX after deploy
```

**Worker Secrets gotcha:** Worker secrets (e.g., `ANTHROPIC_API_KEY`) must be re-declared as `{"type":"inherit","name":"..."}` in the metadata bindings on **every deploy**, or Cloudflare silently drops them. `scripts/deploy.py` handles this.

---

## Inline-script validation (mandatory before every deploy that touched JS)

```bash
python3 -c "
import re
html = open('index.html').read()
scripts = re.findall(r'<script>(.*?)</script>', html, re.DOTALL)
for i, s in enumerate(scripts): open(f'/tmp/s{i}.js','w').write(s)
print(f'{len(scripts)} scripts extracted')
"
for f in /tmp/s*.js; do node --check "$f" 2>&1 || echo "❌ $f"; done && echo "✅ all valid"
```

Run on all `src/*.js` as well: `for f in src/*.js; do node --check "$f"; done`. Catches syntax errors invisible to the human eye before they break the live app.

---

## Architecture patterns

### 1. Three-tier information architecture
- **Sidebar nav** = primary pages: `dashboard`/`expenses`/`income`/`transactions`/`investments`/`analysis`/`subscriptions`/`add`/`import`.
- **⚙️ gear icon** (in header) → `page-settings` = config/maintenance hub.
- **Settings rows** → `page-data` (sync/backup), `page-help` (FAQ), `page-rules` (categorization rules), `page-deleted` (trash).

`goTo` has a **positional idx map** (`{dashboard:0, ..., import:9}`) — reordering nav `<a>` elements shifts indices and breaks the active-state highlight. Keep settings/data/help/rules **out** of this map (they're reached via gear/settings rows, so `links[undefined]` is a safe no-op).

### 2. Theme stored as MODE
`localStorage.budget_theme` holds `'light'|'dark'|'auto'`. `_resolveTheme(mode)` returns the effective theme. `applyTheme(mode)` saves + resolves + updates charts. **iOS Safari quirk**: `matchMedia('(prefers-color-scheme: dark)').addEventListener('change', ...)` doesn't fire reliably — must re-resolve on `visibilitychange`, `focus`, `pageshow` (via `reSyncAuto`).

### 3. "AI tied to a metric" pattern
When KASPI should answer about a specific calculated number (an alert, a deficit, a goal gap):
1. Compute the live numbers in the renderer.
2. Embed them in the question string.
3. Call `kaspiAskAboutAlert(q)` to open KASPI + send.

The trigger button is **purple + ✨** (AI action). The underlying user controls (chips, toggles) stay **lime** (user action). The pairing of color + ✨ prefix is the visual language for "you" vs "AI".

### 4. Event-delegation bindings
```js
document.body.addEventListener('click', e => {
  if (e.target.id === 'X') doX();
  if (e.target.id === 'Y') doY();
});
```
Makes moving elements between pages (e.g., the sync block from import → data) zero-risk — bindings travel with the body listener, not with the element.

### 5. Three-layer help system (NON-overlapping by design)
1. **Onboarding slideshow** (`obShow`, the `#onboarding` overlay) — 4-step animated intro. Auto-shows once via `budget_onboarded` flag; replayable as **"▶️ סיור באפליקציה"** from Settings + help page hero. **This IS the guided tour.**
2. **In-app help page** (`page-help`) — reference: 4-step path with in-app nav buttons + collapsible FAQ via `help-faq` (styled `<details>`).
3. **External guide** (`madrich-naomi.html`) — standalone HTML for sending via WhatsApp / saving as PDF. Mirrors the app's look (sage/lime/Heebo) so it's recognizable.

**DO NOT add a fourth layer.** A DOM-pointing interactive product tour was tried in v1.3 and removed in v1.4 (see "Hard-won lessons" below).

### 6. Double-write persistence
After **any** mutation to `txs`, write to BOTH:
- `budget_overrides` via `persistOverrides()` (the dedicated override store)
- `budget_imports` via `localStorage.setItem(...)` (the full tx state)

Why both? Auto-sync can overwrite `budget_overrides` with a stale cloud version before the latest local change uploads. Updating `budget_imports` in the same tick is a defensive source-of-truth that survives sync races. Apply to every mutation path, **including undo handlers**.

### 7. Mobile cards (the foundation pattern)
`<table class="tx-table tx-cards">` flips rows into flex cards under 768px via `data-cell` attributes + CSS `order:`. For **non-transaction** tables (subscriptions, import history) use the `compact-card` pattern (extra class + same data-cell flex CSS) so a 6-8 column table doesn't fall back to the tall generic stacking.

### 8. Toast on every state change
- Single-item changes → undo toast.
- Bulk changes → count-based confirmation.
- Silent state changes = bug, not stylistic choice. Users must always have feedback + a path to undo.

### 9. Default-unchecked bulk actions
Bulk re-categorize, mass delete, multi-merchant tag → checkboxes default UNCHECKED. The user explicitly selects. Silent mass-mutation is the worst UX failure mode; 63 manual ticks > 63 accidental re-categorizations.

---

## Security model

### Defense-in-depth layers

**Layer 1 — Cloudflare Access** (at the edge, primary defense). Authenticates via Google/email OTP. Strips client-supplied `Cf-Access-*` headers and injects the real `Cf-Access-Authenticated-User-Email` after authentication. Configured for the hostname `budget.nim123n.workers.dev`.

**Layer 2 — Email allowlist in worker.js** (defense-in-depth added 2026-05-23):
```js
const ALLOWED_EMAILS = ['<household-email-1>', '<household-email-2>']; // actual values in assistant memory; never paste them here — this file is in a PUBLIC repo
function authedEmail(request) {
  const email = (request.headers.get('Cf-Access-Authenticated-User-Email') || '').trim().toLowerCase();
  if (!email) return { ok: false, status: 401, error: 'unauthorized — no Access email' };
  if (!ALLOWED_EMAILS.includes(email)) return { ok: false, status: 403, error: 'forbidden' };
  return { ok: true, email };
}
```
All work-performing endpoints (`handleSync`, `handleCategorize`, `handleKaspi`, `handleKaspiAuditBatch`) gate behind `authedEmail`. `handleWhoami` stays **ungated as a diagnostic** — useful for verifying what email Access actually passes when debugging lockouts.

**Layer 3 — API key as Worker Secret** (`ANTHROPIC_API_KEY`). Never in client code, never in environment vars.

### Pending: JWT verification (the bypass-proof close)

The residual risk: if a request somehow reaches the Worker bypassing Access (e.g., a default workers.dev route not covered, a preview deployment, future misconfiguration), a spoofed `Cf-Access-Authenticated-User-Email` header would be trusted. **Cryptographic verification of `Cf-Access-Jwt-Assertion`** closes this:
- Fetch certs from `https://<team>.cloudflareaccess.com/cdn-cgi/access/certs`.
- Verify RS256 signature.
- Extract email claim from JWT.
- Check claim against `ALLOWED_EMAILS`.

Inputs needed: team domain + AUD tag (from CF dashboard → Access → Applications). Test via `/api/whoami` before enabling on work endpoints to avoid lockout.

---

## Hard-won lessons (DON'T repeat these)

### Engineering safety
- **`index.html` can disappear mid-session.** Always `[ -f index.html ] || exit 1` before destructive ops. Recover from `.backups/full_snapshot_*.tar.gz`.
- **Worker Secrets** must be re-declared as `{"type":"inherit","name":"..."}` in metadata bindings on every deploy or CF silently drops them.
- **Cloudflare Access blocks ALL paths** including `/favicon.ico` — only workaround is inline data URI / SVG returned by the Worker.

### Data integrity
- **Historical data migrations** must persist immediately to localStorage — in-memory-only fixes are lost when cloud sync overwrites local data. Run-once flags **without** persistence are a bug pattern.
- **Double-write `txs` mutations** (see Architecture #6) — single-store writes lose data on sync races.

### UX / design
- **Don't stack DOM-pointing product tours** on mobile-first apps with hidden sidebars. They're fragile on iOS Safari, and naming-overlap (two things called "סיור") confuses users. The onboarding slideshow IS the tour. One clear path beats clever-but-brittle layering.
- **Default-unchecked bulk actions.** Opt-in only. Silent mass-mutation is the worst failure mode.
- **Toast on every state change.** Silent mutations break user trust.
- **No page subtitles.** Removed in v1779208473; the page title alone is enough.

### Hebrew / RTL
- **PDF Hebrew text from pdfplumber** comes out in visual order — requires `python-bidi`'s `get_display()` before any regex matching.
- **Hebrew final-letters** (e.g., ן vs נ) are different Unicode codepoints — substring matching across forms requires explicit handling.
- **Onboarding swipe direction for RTL**: swipe right = next, swipe left = back (matches RTL intuition — initial implementation had this reversed).
- **Test in RTL always**, on iPhone SE width (375px) when possible.

### CSS gotchas
- **Always-on components' CSS must be at global scope**, never inside `@media (max-width: 768px)` — recurring footgun.
- **`display:none` inline on `tx-cards` children doesn't work** — the mobile CSS has `display:flex !important`. Use a `.collapsed` class with `display:none !important` instead.
- **`tx-cards` group rows need `display:block !important`** because the table cell flex has `!important` too (see `tr.exp-group-row`).

### Auth / security
- **Allowlist normalization**: lowercase both sides; verify via `/api/whoami` after deploying any auth change before testing work endpoints.

---

## 4 custom Israeli-finance skills (installed in /mnt/skills/user/)

- **`israeli-bank-statement-parser`** — parses Discount CSV / Hapoalim PDF / Isracard PDF+XLSX / MAX / CAL into normalized JSON. Handles RTL, DD/MM/YYYY, ₪/ILS, installments (`תשלום X מתוך Y`), standing orders, refunds, fingerprint dedup.
- **`israeli-budget-categorizer`** — Hebrew merchant matching with brand-suffix noise (`סופר פארם / סופרפארם`, נתניה / הרצליה), final-letter quirks, PAYBOX/BIT recipient resolution.
- **`israeli-installment-tracker`** — groups תשלומים into plans, forecasts future commitment schedule month-by-month.
- **`israeli-self-employed-tax`** — 2026 reference for עוסק מורשה (VAT 18%, advances, NI, PCN874 from Jan 1). Reference only, NOT a CPA substitute.

---

## Communication style with Nimrod

- **Hebrew, terse.** Match his energy — terse when terse, detailed when long. No padding.
- **Code-first**: show actual diffs/snippets, not prose descriptions of what code would do.
- **🅐 🅑 🅒 markers** when offering choices.
- **Big architectural / design decisions** → use agent-council MCP tool (or internal 5-lens council if MCP returns only metadata).
- **Risky changes** → backup first, raise alternatives explicitly before acting.
- **After every deploy**, report the version `vXXXXXXXX`.
- **Bias toward asking ONE clarifying question** over building the wrong thing.
- **Be honest.** If a proposal is bad — say so and propose alternative. If a feature should be removed — recommend it.
