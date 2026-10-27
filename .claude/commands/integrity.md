---
description: Weekly 10-minute integrity pass (includes template-drift check)
---
<!-- tfs: src=universal/commands/integrity.md v=4 sha=4113b0cd2d94 -->
Run the weekly integrity pass. Report findings + fixes, then log the pass as a dated
`docs/decisions.md` line.

- **Mechanical front (run first):** `node <meta-repo>/scripts/check.mjs --repo .` (meta-repo =
  `$TRUSTFLOW_SYSTEMS_HOME`, default `C:/Users/david/Desktop/Projects/MISC/TRUSTFLOW-SYSTEMS`).
  It is read-only. Every FAIL is a finding and every WARN gets named; SKIP rows are opt-in
  checks this repo has not turned on (`optInChecks` in `.tfs.json`). Meta-repo not on this
  machine → **N/A-BLOCKED**, never a silent pass. The points below are the judgment calls the
  script cannot make.
- **Findings become cards.** Every finding that needs action gets a board card inside the pass
  (`gh issue create --label task`, an owner, the TickTick mirror where the repo keeps one); the
  dated decisions line cites the card numbers. A line alone is forgotten the same hour
  (Trustflow-OPs, 2026-10-27).
- **The tracker matches reality** (TASKS.md / PROJECT.md / the issue board) — no zombie
  in-progress items, one owner per claimed task, every Done/closed item has evidence, no
  capture open past one session.
- **STATUS.md** (if present) contains nothing stale-but-undated; the file stays lean (archive
  dead weight).
- **docs/decisions.md** captured the week's real decisions (`D-###`, dated, naming who). Every
  new entry that says something is **not on file** is checked against the ledger it names
  before it is logged; when a recollection contradicts a dated record, the record wins until
  the evidence is read (Trustflow-OPs, 2026-10-12).
- **No contradictions** between the tracker / STATUS / CLAUDE.md / docs plans.
- **Nothing in the repo that shouldn't be** (secrets, dumps, binaries, `.env`) — spot-check
  `git ls-files`.
- **Worktree hygiene** — `git worktree list` shows no orphans; no nested clones or second
  working copies inside the tree.
- **Template drift** — run `node <meta-repo>/scripts/drift.mjs --repo .` (meta-repo =
  `$TRUSTFLOW_SYSTEMS_HOME`, default `C:/Users/david/Desktop/Projects/MISC/TRUSTFLOW-SYSTEMS`)
  and report its table:
  - **UPSTREAM** rows (this repo improved a seeded file) → propose the improvement as a
    one-liner for the meta-repo `inbox/LESSONS.md`.
  - **DOWNSTREAM** rows (canon moved on) → offer `/sync-template`.
  - **CONFLICT** rows → flag for manual merge; never auto-apply.
  - **PURPOSE-MISSING** row (or this repo's workspace-map line still says `[CONFIRM] purpose`)
    → draft ONE sentence on what the project is for, from what the repo itself says (README,
    TASKS/PROJECT, `docs/decisions.md`, recent commits; never invent — if the repo doesn't say,
    ask David). Show it; on David's yes write it into CLAUDE.md's `**Purpose:**` line, the line
    under README's title (client-vault: PROJECT.md's title), and this repo's line in the
    workspace map (`<projects>/CLAUDE.md`, the `[CONFIRM] purpose` part only), then log a
    `D-###` entry quoting his approval with the date.
  - Meta-repo not on this machine → report **N/A-BLOCKED (trustflow-systems checkout not
    found)** — never a silent pass.
  - If drift.mjs notes the last /consolidate ran >35 days ago, say so.

The repo's own `/integrity` additions (if its CLAUDE.md defines any) run after this — they
carry the project-specific tripwires.

**Several repos from one session** (the lobby sweep): run the pass per repo in workspace-map
order, one dated decisions line per repo, this session's own repo last; never pipe the check
front through `tail` or `head`.
