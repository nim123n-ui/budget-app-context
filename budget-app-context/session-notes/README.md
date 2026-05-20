# Session Notes

Personal log of work sessions on the budget app. **Optional** — only fill these in if you find journaling useful.

## Format

One file per session. Name pattern: `YYYY-MM-DD-{short-topic}.md`

Example: `2026-05-20-wise-migration.md`

## Template

See [`TEMPLATE.md`](./TEMPLATE.md). Copy it for each new session.

## Why these exist

When you come back to the project after a week or a month, the codebase tells you *what* exists but not *why*. Session notes capture:

- Decisions made and the alternatives considered
- Bugs hit and how they were resolved
- Things tried that didn't work (so you don't re-try)
- Ideas parked for later
- Open questions that need attention next session

For AI sessions: a fresh Claude can read the most recent session note and immediately know what you were last working on. Much faster than re-explaining.

## Privacy note

Session notes can contain personal observations ("I was tired and made a mistake here"). If you don't want those public, either:

- Keep this repo private, OR
- Use a separate `.private.md` suffix (gitignored), OR
- Sanitize before committing

The `.gitignore` excludes `*.private.md` by default.
