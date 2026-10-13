---
description: Pre-send gate on a client-facing document
argument-hint: <path to the draft>
allowed-tools: Read, Grep, Glob, Bash(git log:*), Bash(date:*)
---
<!-- tfs: src=templates/client-vault/commands/gate.md v=1 sha=a2996603ccd9 -->
Run the pre-send gate on `$1`. **Report only. Do not edit it, do not send it.**

Today is !`date +%Y-%m-%d`.

Read `$1` in full, plus `docs/decisions.md`, `01-client/comms-log.md`, `PROJECT.md`, and any
pricing/contract source-of-truth files under `02-commercial/`.

### Leak checks — these are the ones that cost real money

1. **Every HTML review comment** (`<!-- … -->`). List each and whether it is OPEN or
   RESOLVED. **Any OPEN comment blocks the send.**
2. **Any review note in bare parentheses** rather than an HTML comment — bare parens survive
   into a PDF.
3. **Any fact whose only source is an internal doc or a private channel** — competitor
   names/cost history, staffing history, internal hour/rate figures, decomposed cost numbers,
   internal timeline shorthand. Quote the sentence and name where it came from.
4. **Anything above the client-facing `---` line** that would ship if someone converted the
   file to PDF without stripping the header block.

### Consistency checks

5. **Every number** against the vault's pricing source of truth (`02-commercial/`) and any
   client-visible ceiling on record in decisions.md.
6. **Every promise** against logged commitments — flag anything stated more strongly here
   than in decisions.md.
7. **Every scope label** against the decided scope — flag any text selling something broader.
8. **Every date:** absolute, correct day-of-week, still in the future.
9. **Any decision cited that is still `Status: PROPOSED`.** Selling an unratified position is
   a finding, not a nit.

### Voice check

Em-dashes (client-facing register: none), length, preachiness, and protective apparatus that
belongs in the agreement rather than the prose.

### Human-only gate

If this vault keeps a David-only never-say list under `99-internal-private/`, you must not
read it — end the report by telling David to check the draft against it himself.

### Output

`BLOCKERS`, then `SHOULD-FIX`, then `NITS`. If there are zero blockers, say so plainly.
