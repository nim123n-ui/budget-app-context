# Budget App — Context Repo

Context files for the Hebrew/RTL personal budget app deployed at `https://budget.nim123n.workers.dev/`.

**This repo is for AI agents** (Claude, Cursor, ChatGPT, etc.) — not for the app's source code. The app code lives in a Cloudflare Worker; this repo holds the *contract* of what the app should look and feel like.

## What's in here

- **`CLAUDE.md`** — Entry point for AI sessions. 47 lines. Read this first.
- **`DESIGN.md`** — Full design system (475 lines, 23KB): colors, typography, components, RTL rules, do's and don'ts.
- **`design-refs/wise-DESIGN.md`** — The Wise design system this app is inspired by. Reference only.
- **`session-notes/`** — Personal notes from each work session (optional, owner-maintained).

## How to use in a new AI session

### From Claude (web/desktop):

Paste this into your first message:

> Read these files before starting:
> - https://raw.githubusercontent.com/USERNAME/REPO/main/CLAUDE.md
> - https://raw.githubusercontent.com/USERNAME/REPO/main/DESIGN.md
>
> Then I'll tell you what I need.

Claude will `web_fetch` both files, understand the context, and follow the design rules. Replace `USERNAME/REPO` with your actual repo path.

### From Cursor / Continue / etc:

Clone this repo next to your app code:
```bash
git clone https://github.com/USERNAME/REPO.git ./context
```

Then point your agent at `./context/CLAUDE.md` and `./context/DESIGN.md`.

## License

Personal project — no specific license. Don't redistribute as your own design system. If you found something useful here, you can borrow patterns, but the Wise reference is independently sourced from [getdesign.md](https://getdesign.md/wise/design-md).

## Origin

These files were collaboratively designed over an 8-day session with Claude (Anthropic) in May 2026, then committed to this repo as a living context for future iterations.
