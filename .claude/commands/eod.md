---
description: Session-end ritual — trackers, decisions, captures, harvest, commit, push
---
<!-- tfs: src=universal/commands/eod.md v=4 sha=45a84db9bbf1 -->
Now is !`date '+%Y-%m-%d %H:%M %Z'`. Every date or time written this session is read from that
clock at the moment of writing, never typed from memory or an estimate: a stamp is a fact.

Run the session-end ritual (global process law; the repo's CLAUDE.md may add steps), in order:

1. **Rewrite the tracker files to current truth — keep them LEAN.** (TASKS.md/STATUS.md, the
   PROJECT.md hub, or the issue board — whichever this repo uses.) Completed items move
   to `archive/`, never left inline. Every Done item carries evidence. If the repo tracks work
   in GitHub Issues instead, update every issue touched this session (evidence comment + column
   move — no evidence comment, no close). If a peer session is on this engagement or repo
   (`ListAgents`), tell it before the push: a line changed in its repo, a shared path moved or
   renamed, a D-number taken.
2. **Log unlogged decisions** in `docs/decisions.md` (`D-###` entry, newest first, naming who
   decided). **Before allocating a number, check every ref, not just this working tree** — two
   sessions reaching for "the next number" is how duplicate D-numbers are born:
   ```sh
   git fetch -q; git log --all -p -- docs/decisions.md | grep -oE '^[-+ ]?(- )?\*\*D-[0-9]+' | grep -oE 'D-[0-9]+' | sort -t- -k2,2n -u | tail -3
   ```
   (Counts entry headers only — a D-number cited inside an entry, like another repo's, is not
   a claim. Use this repo's decisions-log path if it differs.) If any branch holds an unmerged
   D-number, say so and stop before writing. Run this check **after the pull and immediately
   before writing the entry**, and read the newest entry in the working tree at that moment: a
   peer session may have taken the number since you first looked (name yours to it over the
   channel, D-020). Re-read any tracker line you are about to change after the pull as well — a
   pre-written edit asserts on the old line. A script that files an entry re-reads the ledger
   after pulling and refuses a taken number; printing the next free number and appending anyway
   is no guard.
3. **Sweep captures** (TASKS.md `## Captures` block and/or `gh issue list --label capture
   --state open`). A capture never stays open across two sessions; triage or
   close-with-pointer now.
4. **Template harvest — one question:** did this session invent or bend a rule, command, or
   doc format? If yes, append ONE line — `- YYYY-MM-DD [<repo-name>] <one-liner>` — to
   `<meta>/inbox/LESSONS.md` (meta = `$TRUSTFLOW_SYSTEMS_HOME`, default
   `C:/Users/david/Desktop/Projects/MISC/TRUSTFLOW-SYSTEMS`). The line states the rule, never
   client data, secrets or personal details. Then commit and push that one file — a written
   law-8 exception (D-015); canon itself still changes only through `/consolidate`:
   ```sh
   git -C "<meta>" pull --rebase --autostash -q
   printf '%s\n' "- YYYY-MM-DD [<repo-name>] <one-liner>" >> "<meta>/inbox/LESSONS.md"
   git -C "<meta>" commit -q -m "harvest: <repo-name> YYYY-MM-DD" -- inbox/LESSONS.md
   git -C "<meta>" push -q
   ```
   `commit -- <path>` commits only that file, even if another session left other changes in
   the meta-repo. Rejected push → pull `--rebase` again (the file is union-merged) and push.
   Meta-repo not on this machine → record it as a local capture (step 3 mechanism) tagged
   `harvest:` instead.
5. **Regenerate AGENTS.md if CLAUDE.md changed this session** (check `git status` /
   `git diff HEAD --name-only`): banner line
   `<!-- GENERATED from CLAUDE.md by /eod — edit CLAUDE.md instead -->` followed by a verbatim
   copy of CLAUDE.md's body. Commit both together.
6. **Commit** as `name: what changed + evidence`. Right before it, run the check front
   (`node <meta>/scripts/check.mjs --repo .`) **unpiped** — no `| tail`, no `| head`; a pipe
   swallows the exit code and the FAIL with it. **Push** if a remote exists; on rejection
   `git pull --rebase` (union-merge tracker files, keep BOTH sessions' lines), push again.
7. **Worktree close-out** (if in one): merged same-day (default) or explicitly parked with one
   tracker line — `- parked: <branch> — <why> — until <date or event>` in STATUS.md
   (automation), TASKS.md (generic) or PROJECT.md (vault). `check.mjs` C7 reads that line, and
   it goes when the branch merges or dies — see the `worktree-mechanics` skill.
8. End with a **one-line pickup pointer** for the next session.

**No tracker here?** Say so. If the folder is a working kit (a RUNBOOK or decisions log, no
repo), run the steps against what exists — log the decision there, write a dated pickup line —
and name each step that was N/A. **Before the first `git add` in a folder that was never a
repo**, run a value-level secret scan: token formats (`ghp_`, `github_pat_`, `sk-`, `AKIA`,
`xox`), password-hash prefixes (`$6$`, `$2b$`, `$argon2`), files named `*password*` or
`*secret*`, and any client-data listing. Put every hit in `.gitignore`, then ask where the
remote goes. Offer `/new-project` only when the folder is meant to become a project.
