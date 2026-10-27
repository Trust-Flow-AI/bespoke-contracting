---
description: Pre-send gate on a client-facing document
argument-hint: <path to the draft> [--deep]
allowed-tools: Read, Grep, Glob, Bash(git log:*), Bash(date:*), Bash(pdftotext:*)
---
<!-- tfs: src=templates/client-vault/commands/gate.md v=2 sha=7b7a5422e51e -->
Run the pre-send gate on `$1`. **Report only. Do not edit it, do not send it.** `--deep` in
`$ARGUMENTS` runs the deep mode below; it is required for anything priced, contractual, or sent
as a PDF.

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
4. **The file holds only what the client gets.** A header above the client-facing `---` line is
   allowed (it is stripped at the send); nothing may sit below the send text. Call guides,
   answer maps and reviewer notes live in `<name>-internal.md` beside the draft; any of them
   inside the draft is a blocker. Our own people's personal phone numbers are a blocker too.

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

### Deep mode (`--deep`; required when priced, contractual, or a PDF)

Run independent read-only lenses in parallel (subagents, each reading the draft and the record
cold), then merge their findings into the report: **fidelity to the record** (every number,
date and promise against decisions.md and `02-commercial/`), **the client as reader** (what
they will take it to mean, what they will ask next), **rails and leak grep** (the leak checks
above, run again from scratch), **scope protector** (anything sold beyond the decided scope),
**pessimist** (how this sentence costs money later). One lens alone passed a proposal that six
lenses found six blockers in (height-automation-planning, 2026-09-22).

If the document ships as a PDF, gate the PDF, not the source: render it with the vault's
committed generator script, then `pdftotext -layout <pdf> -` and run the checks on that text
(a stale PDF is the usual find). The PDF itself stays gitignored.

### Human-only gate

If this vault keeps a David-only never-say list under `99-internal-private/`, you must not
read it — end the report by telling David to check the draft against it himself.

### Output

`BLOCKERS`, then `SHOULD-FIX`, then `NITS`. If there are zero blockers, say so plainly, and end
with one line the comms-log entry can carry verbatim: `gated <YYYY-MM-DD HH:MM>,
<deep|standard>, <N> blockers`.

### After the send (what `/file` records)

When the document goes, stamp the gated `.md` on its first line:
`<!-- Lifecycle: SENT <YYYY-MM-DD> (D-###, msg <id>) -->`; later edits become a new dated
version. The comms-log entry is written from the **sent** copy (message id, size, attachment
list — a 1 KB send means the PDF never attached), never from the draft, and carries the gate
line above, so the record says whether the gate ran.
