---
description: Capture a stray thought (title = the thought)
---
<!-- tfs: src=universal/commands/capture.md v=2 sha=b09025a4b9da -->
Capture a stray thought so it isn't lost. Captures are the idea inbox: **the title IS the
thought**, triaged at the next session start, never left open across two sessions.

**The thought:** $ARGUMENTS

1. **Decide the title.** If a thought is given above, use it verbatim (trim to one concise
   line — a capture is a pointer, not the work). If empty, summarize the thing just discussed
   and confirm with the user first.
2. **Record it.** Repo with GitHub remote — make sure the label exists (a fresh repo has none;
   this is a no-op when it does), then file the issue:
   ```sh
   gh label create capture --color FBCA04 --description "Idea inbox - triage next session" 2>/dev/null || true
   gh issue create --label capture --title "<the thought>" --body "Captured <YYYY-MM-DD> mid-session. Idea inbox — triage at next session start. Context: <one line>."
   ```
   Local-only repo: append to the `## Captures` block in TASKS.md as
   `- <the thought> (name, YYYY-MM-DD)`.
3. **Confirm in one line** and return to whatever was in progress. Zero ceremony.

One coherent thought per capture — a ranked list is one thought when the order is the point.
This never edits STATUS.md or decisions.md.
