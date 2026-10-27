---
description: Pull template-canon updates into this repo (drift-checked, conflict-safe)
---
<!-- tfs: src=universal/commands/sync-template.md v=2 sha=b91b65566f73 -->
Sync this repo's seeded files with trustflow-systems canon. Meta-repo =
`$TRUSTFLOW_SYSTEMS_HOME`, default `C:/Users/david/Desktop/Projects/MISC/TRUSTFLOW-SYSTEMS`.
If it isn't on this machine, stop and say so (fix:
`gh repo clone Trust-Flow-AI/trustflow-systems "<default path>"`).

1. Run `node <meta-repo>/scripts/drift.mjs --repo .` and show the table.
2. **DOWNSTREAM** files (canon newer, no local edits) and **SYNCED-UNSTAMPED** files (content
   already matches canon, stamp stale): list them, ask which to apply, then run
   `node <meta-repo>/scripts/drift.mjs --repo . --apply <dest> [<dest>…]`. The script rewrites
   content + stamp and updates `.tfs.json`. **MISSING** rows (a canon file this repo never got,
   such as a new skill) and **RETIRED** rows (a file canon no longer seeds, such as a removed
   command) apply the same way: apply seeds the one and deletes the other with its ledger entry.
   CLAUDE.md sections are named `CLAUDE.md#doctrine` / `CLAUDE.md#type`. After an apply that
   touched CLAUDE.md, regenerate AGENTS.md (banner + CLAUDE.md verbatim, `/eod` step 5).
3. **CONFLICT** files (both moved): show `--diff <dest>` and merge by hand in-session, the user
   deciding line by line. After the merge: if the result deliberately matches canon, re-run
   drift (it now reads SYNCED-UNSTAMPED) and apply; if the local improvement should win,
   leave it — it reads UPSTREAM and gets harvested instead.
4. **UPSTREAM** files are never overwritten by this command — propose a harvest line for the
   meta-repo `inbox/LESSONS.md`.
5. Single-repo mode: do not commit — the session's normal `/eod` carries the commit with
   evidence.

**Batch sync from one session** (after a canon release, from the meta-repo or a lobby session):
for each stamped repo in the workspace map, `git pull --ff-only` → drift → `--apply` on the
DOWNSTREAM, MISSING and RETIRED rows only (CONFLICT rows are left for David; UPSTREAM rows are
harvested, never overwritten) → regenerate AGENTS.md if CLAUDE.md changed → drift must read
all-OK → `git commit -- <synced paths>` (other sessions' files stay untouched) → push. A shared
repo (law 8) takes the same change as a PR from a detached worktree off `origin/main` at a short
path (`git -c core.longpaths=true worktree add --detach <short path> origin/main`), removed
after the merge. A repo that gates on signed commits checks `git log -1 --format=%G?` reads `G`
before the push. Untemplated repos get universal changes by hand, and the release's D-entry
names them.
