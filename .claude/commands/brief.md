---
description: Session start — where the engagement stands, in ten lines
allowed-tools: Read, Grep, Glob, Bash(git log:*), Bash(git branch:*), Bash(git status:*), Bash(date:*)
---
<!-- tfs: src=templates/client-vault/commands/brief.md v=1 sha=4536a50c2659 -->
Orient me. Today is !`date +%Y-%m-%d`.

Read `PROJECT.md`, `docs/decisions.md` and `01-client/comms-log.md` in full. Then check:

```
git branch -a
git log --oneline --all --not HEAD
git status --porcelain
```

Print **ten lines, no preamble**:

1. Today's date and the next milestone with days remaining
2. The current blocker, in one sentence
3. Top three next actions, in priority order
4. Anything with `Status: PROPOSED` that is already being relied on client-facing
5. Any branch holding unmerged D-numbers, or an uncommitted working tree
6. Any document whose lifecycle marker says LIVE but whose last-touched date is older than the newest file in its folder
7. The single most recently settled fact, so I know where we left off

If any of 4, 5 or 6 come back empty, say "clean" for that line rather than dropping it.

Do not summarize the engagement. I know what it is. Tell me what moved and what is in the way.
