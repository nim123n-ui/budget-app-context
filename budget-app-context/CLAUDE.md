# Budget App — for future Claude sessions

A personal/family budget app for Hebrew-speaking users in Israel. Tracks bank statements, categorizes transactions, projects cashflow.

## First actions when picking up this project

1. **Read `DESIGN.md`** (in this directory). The visual contract — colors, typography, components, RTL rules, AI vs action button split. If you change UI, follow it. If you don't read it, you'll re-make decisions we already made.
2. **Read `design-refs/wise-DESIGN.md`** — the Wise reference this design system is based on. Useful for context on why we picked sage canvas + lime CTA + 24px corners.
3. **Read the most recent transcript** in `/mnt/transcripts/`. Catches you up on recent work, decisions, and pending items.

## Tech stack
- Frontend: vanilla HTML + JS (no framework), CSS variables for theming
- Backend: Cloudflare Worker + KV (single-user, Cloudflare Access protected)
- AI: Claude Haiku via Anthropic API (categorization, merchant tagging, chat agent KASPI)
- Hebrew-first, RTL, mobile-first, light + dark themes

## Quick commands
```bash
cd /home/claude/deploy
python3 scripts/deploy.py    # deploys via wrangler (requires $TOKEN env)
```

## Critical principles (the short version of DESIGN.md)

- **Lime brand `#9fe870`** for user actions ("הוסף", "שמור", "הורד")
- **Purple `#7c3aed`** ONLY for AI features — always paired with `✨` prefix
- **Sage canvas `#e8ebe6`** + white cards, 24px radius
- **Heebo font**, no exceptions
- **Mobile-first**: `.tx-table.tx-cards` flips tables into cards under 768px
- **RTL always** — test every layout in `dir="rtl"`
- **Persist state** to localStorage for collapsed sections, sort modes, etc.
- **Read DESIGN.md before adding UI components.** That's the whole point of having it.
