---
description: Run the vault consistency battery
allowed-tools: Read, Grep, Glob, Bash(git status:*), Bash(git log:*), Bash(git branch:*), Bash(git worktree list:*), Bash(git check-ignore:*), Bash(git ls-files:*), Bash(date:*), Bash(grep:*), Bash(ls:*), Bash(find:*)
---
<!-- tfs: src=templates/client-vault/commands/lint.md v=1 sha=11af777512ee -->
Run the vault consistency battery in `docs/CONSISTENCY-CHECK.md`. Today is !`date +%Y-%m-%d`.

That file carries the **canonical-values table** — the numbers, names, spellings, and dates
every current document must agree on — plus the check list. **If it doesn't exist yet, build
it now with the user** (canonical values first, then the starting battery below) and log a
D-number. A battery checking against stale canon is worse than no battery — if a canonical
value changed since it was written, say so before running anything.

Starting battery (adapt per engagement):

1. Money figures match the canonical table everywhere current.
2. Dates are absolute, correct day-of-week, and not silently past.
3. Names and spellings match canon (people, companies, products).
4. Scope labels match the decided scope.
5. No `Status: PROPOSED` decision is relied on as settled in a current doc.
6. Lifecycle markers: nothing marked LIVE that a newer document supersedes.
7. Nothing tracked in git that the boundaries forbid (client data, PII) — `git ls-files`
   spot-check.

**Rules for reporting:** a hit inside a call digest, a comms-log entry, or a file whose
lifecycle marker is `RECORD` or `SUPERSEDED` is **not a failure** — those are historical
records of what was said or believed at the time; say so and move on. A hit in current docs
(`02-commercial/`, `04-technical/`, `PROJECT.md`) **is** a failure. Do not fix anything —
report, ranked by consequence, and let the user choose.

End with one line: how many checks passed, and the single most consequential thing found.
