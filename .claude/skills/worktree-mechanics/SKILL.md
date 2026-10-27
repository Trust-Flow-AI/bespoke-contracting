---
name: worktree-mechanics
description: How to create, finish, and clean up git worktrees in this repo — the two sanctioned layouts, the finish sequence, and the Windows long-path removal trap. Use when adding, listing, merging, or removing a worktree.
---
<!-- tfs: src=universal/skills/worktree-mechanics/SKILL.md v=2 sha=5037cdbd84b4 -->

# Worktree mechanics

Two sanctioned layouts. The prohibition that governs both — **never `git clone` a second working
copy on a machine that already has one** — lives in the root `CLAUDE.md`; it applies whether or
not this skill is loaded.

- **Claude Code harness worktrees** live at `.claude/worktrees/<slug>` on branch `claude/<slug>`.
  The harness creates and removes these; that path is gitignored. This is the common case.
- **Manual worktrees** live in a sibling folder, never inside the repo:
  `git worktree add ../<repo>-worktrees/<slug> -b <name>/<slug> main`

Run `git worktree list` first — the main working tree counts as a session's tree. To finish a
manual worktree: from the main tree `git pull --ff-only` → `git merge <branch>` → `git push` →
`git worktree remove …` → `git branch -d <branch>`. `git worktree prune` if a folder was deleted
by hand.

## Parking a branch on purpose

A branch that waits on a go (a phase built ahead of its soak week, a research spike) is parked,
not orphaned, with one tracker line — STATUS.md for an automation repo, TASKS.md for generic,
PROJECT.md for a vault:

```
- parked: <branch> — <why> — until <date or event>
```

`check.mjs` C7 reads that line and lists the branch as `parked (noted)` instead of warning; the
line goes when the branch merges or dies (`/eod` step 7). A branch with no such line is an
orphan: merge it or delete it.

## Before removing anything

Check each worktree against the **remote**, not local main — a stale main tree makes merged
branches look unmerged (skip the remote comparison while the repo has no remote; compare
against local main and be sure main is where the merge landed):

```sh
git -C <worktree> status --porcelain          # must be empty
git -C <worktree> ls-files --others --exclude-standard | wc -l   # untracked; must be 0
git merge-base --is-ancestor <branch> origin/main && echo SAFE
```

`git branch -d` refuses branches whose commits aren't in local main, so `git pull --ff-only`
first — then `-d` succeeds without ever needing `-D`.

## Windows long-path trap (proven in Forgelightco, 2026-08-03)

`git worktree remove` fails with `error: failed to delete '<path>': Filename too long` when the
worktree contains deeply nested paths past Windows' 260-char MAX_PATH. Git still deregisters the
worktree, so `git worktree list` looks clean while the files stay on disk.

Clear the leftover with robocopy, which is not MAX_PATH-bound:

```powershell
$target = "<absolute path to the leftover worktree dir>"
$empty  = Join-Path $env:TEMP "empty_mirror"
New-Item -ItemType Directory -Path $empty -Force | Out-Null
robocopy $empty $target /MIR /NFL /NDL /NJH /NJS /R:1 /W:1   # exit 2 = success here
Remove-Item -LiteralPath $target -Recurse -Force
Remove-Item -LiteralPath $empty  -Recurse -Force
```

Then `git worktree prune` to clear any stale admin entry under `.git/worktrees/`.

## The .env hardlink

If scripts resolve `.env` relative to their own root, they die in worktrees. The fix is a
hardlink to the main tree's `.env`. Consequence at cleanup time: deleting the worktree removes
one link, not the file — the main tree's `.env` survives (verify with `stat -c '%h' .env`,
which drops from 2 links to 1).
