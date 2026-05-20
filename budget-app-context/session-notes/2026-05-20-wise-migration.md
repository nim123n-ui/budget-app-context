# 2026-05-20 — Wise migration + DESIGN.md

**Duration:** ~2 hours (continuation of 8-day project)
**Mode:** With Claude

## What we did

- Discovered [getdesign.md](https://getdesign.md) — the DESIGN.md collection
- Picked **Wise** as the design reference (closest fintech analogue)
- Downloaded Wise's full DESIGN.md (475 lines)
- Migrated app colors: sage canvas + lime brand + warm-ink dark
- Applied 24px signature radius to buttons, modals, hero-card
- Resolved 2 caveats: hybrid purple-AI / lime-action split + warm dark mode
- Wrote our own `DESIGN.md` (475 lines) documenting all decisions
- Wrote `CLAUDE.md` as entry point for future AI sessions
- Set up this context repo on GitHub

## Decisions made

| Decision | Alternative considered | Why we picked this |
|---|---|---|
| Wise as reference (not Linear/Stripe/Revolut) | Multiple fintech designs | Closest fit: friendly, money-focused, green-accented, mobile-first |
| Hybrid purple/lime (not pure Wise "one accent") | Strict Wise (all lime) | Semantic split: purple = AI does, lime = you do. Worth violating one rule for clarity. |
| Heebo (not Wise Sans) | Wise Sans / Inter only | Hebrew RTL requires Heebo. Non-negotiable. |
| Manual attach (not GitHub auto) | GitHub-deployed for `web_fetch` | Cloudflare Access blocks direct fetch; manual attach is simpler |
| GitHub upgrade later | Full public site | Lightweight, control over visibility |

## Bugs hit + fixes

- **Bug:** Cloudflare Access blocks `web_fetch` on deployed `.md` files
  **Fix:** Bundle files into a separate public GitHub repo (this one). Manual attach as fallback.

## Things that didn't work (and don't try again)

- `white-space:normal !important` on group rows — caused amount + count to overlap with merchant text. Required full restructure to 2-line layout with `colspan="7"`.

## Parked for later

- Goal Mode (Super-KASPI v2)
- Decision Mode ("should I buy X?")
- Receipt OCR / voice input
- Real estate dashboard
- Push notifications
- Telemetry-driven sidebar consolidation (after 1 week of usage data)

## Open questions

- [ ] Should we also push the actual app source (index.html, worker.js) to a separate code repo?
- [ ] Is the `ai-accent` purple still right in dark mode, or should it shift slightly?
- [ ] Should `session-notes/` become public commits or private notes?

## What's deployed at end of session

Version: `v1779257074`
URL: https://budget.nim123n.workers.dev/

## Notes for next-me

The DESIGN.md is the source of truth now. If Claude or you ever feels tempted to "tweak just one color", read the Do's/Don'ts first. The Wise migration was hard-won — the lime/purple split, the sage canvas, the 24px radius — these took 2 hours of iteration. Don't accidentally undo them.

If something visual feels off, **first** read `DESIGN.md`, **then** decide if the rule needs to change (which is fine — just update DESIGN.md to v1.1 with the rationale).
