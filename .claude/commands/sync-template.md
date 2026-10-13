---
description: Pull template-canon updates into this repo (drift-checked, conflict-safe)
---
<!-- tfs: src=universal/commands/sync-template.md v=1 sha=227bffb332fe -->
Sync this repo's seeded files with trustflow-systems canon. Meta-repo =
`$TRUSTFLOW_SYSTEMS_HOME`, default `C:/Users/david/Desktop/Projects/MISC/TRUSTFLOW-SYSTEMS`.
If it isn't on this machine, stop and say so (fix:
`gh repo clone Trust-Flow-AI/trustflow-systems "<default path>"`).

1. Run `node <meta-repo>/scripts/drift.mjs --repo .` and show the table.
2. **DOWNSTREAM** files (canon newer, no local edits) and **SYNCED-UNSTAMPED** files (content
   already matches canon, stamp stale): list them, ask which to apply, then run
   `node <meta-repo>/scripts/drift.mjs --repo . --apply <dest> [<dest>…]`. The script rewrites
   content + stamp and updates `.tfs.json`.
3. **CONFLICT** files (both moved): show `--diff <dest>` and merge by hand in-session, the user
   deciding line by line. After the merge: if the result deliberately matches canon, re-run
   drift (it now reads SYNCED-UNSTAMPED) and apply; if the local improvement should win,
   leave it — it reads UPSTREAM and gets harvested instead.
4. **UPSTREAM** files are never overwritten by this command — propose a harvest line for the
   meta-repo `inbox/LESSONS.md`.
5. Do not commit — the session's normal `/eod` carries the commit with evidence.
