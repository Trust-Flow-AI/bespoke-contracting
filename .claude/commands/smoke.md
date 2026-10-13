---
description: Run the post-change smoke test (change-protocol step 4)
---
<!-- tfs: src=universal/commands/smoke.md v=2 sha=973e5e7e360c -->
Run the repo's smoke test and report a one-line result with evidence for each step. Change
nothing.

- **First, the mechanical front:** `node <meta-repo>/scripts/check.mjs --repo .` (meta-repo =
  `$TRUSTFLOW_SYSTEMS_HOME`, default `C:/Users/david/Desktop/Projects/MISC/TRUSTFLOW-SYSTEMS`) —
  read-only; every FAIL is a smoke failure, WARNs get named. Meta-repo not on this machine →
  N/A-BLOCKED for this step.
- If the repo defines its own `/smoke` or a smoke checklist in its CLAUDE.md, that is the
  test — run it exactly.
- If it defines none, report **N/A-BLOCKED (no smoke checklist defined for this repo)** and
  suggest adding one — never a silent pass, never a skip.

Every step reports **PASS / FAIL / N/A-BLOCKED(reason)** — a blocked step is never a pass.
