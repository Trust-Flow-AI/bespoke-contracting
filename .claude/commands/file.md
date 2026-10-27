---
description: File this session — comms log, decision log, status block, commit
allowed-tools: Read, Edit, Write, Grep, Glob, Bash(git status:*), Bash(git diff:*), Bash(git add:*), Bash(git commit:*), Bash(git log:*), Bash(git branch:*), Bash(date:*), Bash(grep:*)
---
<!-- tfs: src=templates/client-vault/commands/file.md v=3 sha=6ae9faca6aaf -->
Close out this working session. Records are a byproduct of work, not a chore. Do all four
steps in order, and do not skip one because "nothing much happened."

Now is !`date '+%Y-%m-%d %H:%M %Z'`. Every time written into an entry this session is read from
that clock at the moment of writing, never typed from memory or an estimate: a stamp is a fact.

**1. Client touch?**
If anything went to or came from the client's people (contacts in `PROJECT.md`) this session,
append to `01-client/comms-log.md`, newest at bottom, in the house format: date · time ·
channel · from → to, then one paragraph of what it *means for us*, then every commitment made
with its due date. A call or email with real substance gets its own digest under
`01-client/calls/` or `03-discovery/`, cited from the log entry.
For an email, search for its Gmail message id first: `grep -rn "<id>" 01-client/`. If the
mailroom bot already wrote it (a block ending in a `<!-- mailroom:msg=<id>;… -->` marker), amend
that block in place, keeping the marker line, and add what it means for us. Never write a second
entry for the same email. Put the id in any entry you write yourself (as `msg <id>`), so the
bot sees it was filed by hand and only adds a pointer.

**2. Decision?**
Anything now settled that was open, or any commitment we can no longer walk back, gets a
D-number.

⚠ **Before allocating a number, check every ref — not just this working tree:**
```
git log --oneline --all --not HEAD
git branch -a
grep -oE '^- \*\*D-[0-9]{3}' docs/decisions.md | head -5
```
Two parallel sessions both reaching for "the next number" is how duplicate D-numbers are born.
If any branch holds unmerged D-numbers, say so and stop before writing. Run the check **after
the pull and immediately before writing**, and read the newest entry at that moment: a peer
session may have taken the number since you first looked (name yours to it over the channel).
Re-read any PROJECT.md or comms-log line you are about to change after the pull as well; a
pre-written edit asserts on the old line. New entry only
(newest first), never edit an existing one. Amendments are `**D-0NN update · <date> · …**`.
Status is one of `active | PROPOSED | RESOLVED | recorded fact | SPENT`.

**3. Status.**
Rewrite the status block in `PROJECT.md` — rewrite, do not append. What changed, what is
blocked, the next milestone with its absolute date, and Next Actions in priority order. Delete
anything no longer true. If a document became SPENT or SUPERSEDED this session, stamp its
lifecycle marker now.

**4. Commit.**
Summary line = the outcome plus the D-numbers created or resolved. Body = concrete changes,
one per line. Match the existing log style. Show me the message before committing.

Then print exactly five lines: what I filed · what is still open · what is blocking · days
until the next milestone · anything I noticed that contradicts an existing document, and where
I stamped it.

`/file` is the vault's deep close-out. `/eod` still runs after it for the universal tail
(template harvest, AGENTS.md regen, push) — its tracker step is already satisfied.
