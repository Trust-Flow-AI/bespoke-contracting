<!-- GENERATED from CLAUDE.md by /eod — edit CLAUDE.md instead -->
# CLAUDE.md — bespoke-contracting

<!-- tfs:begin doctrine src=doctrine/universal.md v=4 sha=4fcab1dd7b6f -->
## How we work (TrustFlow universal doctrine)

These rules apply in every TrustFlow / ForgeAhead repo. Project-specific sections below add to them; they never override them.

### Session ritual
- **Start:** read this file, then the tracker (TASKS.md / STATUS.md / PROJECT.md — whichever this repo uses), then `git status` + `git log --oneline -3`. If a remote exists, `git pull --ff-only` before touching anything (unless this repo's own rules make pulling the user's call). Then `ListAgents`; if a peer session is on this engagement or repo, send it one line: who you are, what you are on, what you will touch (the full protocol: Trustflow-OPs `docs/cross-session-collaboration-2026-10-15.md`, D-054).
- **End:** run `/eod`. A session that skips the ritual leaves the repo lying about its own state.
- Mid-session stray thought → `/capture`, then straight back to work. Weekly → `/integrity`. After any state-changing run → `/smoke`.

### The laws
1. **AI is allowed; unexplainable work is not.** If a change can't be walked line by line — what it does, why it's there — it doesn't ship. "The AI wrote it" is never an explanation.
2. **Dry run before wet run.** Every script that changes state gets a dry-run mode, and the dry run must read clean before the real run.
3. **Confirm the target before any write; read back after.** Say out loud what store/env/repo a write is pointed at — wrong-target writes, not typos, are how real damage happens. After the write, read the result back and verify it landed. On a client's live system (store, books, board, DNS, a deploy from `main`): one line to David by text first — what, where, when — unless he is in the session. Notice, not approval; proceed unless he answers stop (HQ D-063).
4. **Secrets and PII never touch git.** Private repo ≠ confidential repo. Keys live in the password manager and gitignored `.env` files; a committed secret is a stop-everything incident — deleting it later does not remove it from history.
5. **No evidence, no "done."** Done = command output, a link, a screenshot, an order number. "Unknown" is an honest status; a plausible guess is not. Every recorded fact carries a date, and a time stamp is read from the clock when the line is written (`date`), never typed from memory or an estimate: a stamp is a fact.
6. **Decisions get written down** in `docs/decisions.md` as numbered `D-###` entries, newest first: what was decided, why, what it replaced, who decided. Superseded entries get marked, never deleted or edited — amendments are new entries. A ruling is quoted verbatim with its date; a short answer ("A", "yes") is read back to David in a full sentence before it is logged; a flag that says a human confirmed something carries who and when.
7. **Look it up or flag it — never infer.** A fact needs a source you can point to; otherwise it ships flagged `[CONFIRM]`, not as fact. Before an ask goes to a client or partner, answer it from our own systems and their public record first (the platform or store API, the repos, the mailbox, their listing, the audit log); ask only what nothing on file answers, and ride that ask on something they already do. **Findings are free, changes are expensive** — notice and report constantly; unverified claims, unrequested changes, and scope creep are liabilities.
8. **Git discipline.** Shared repos: branch → PR → review — nobody pushes to main. Solo repos: main is fine; `/eod` is the discipline. A ledger-only PR (one decisions entry, no code) that records a ruling David gave in that same session may be merged by the filing session; code PRs wait for a second review: a teammate, or, when none is free within one working day, a fresh-context Claude review posted on the PR with the repo's battery green; money math (payout rules, pricing and rate logic, invoice math) waits for a human second reviewer (HQ D-072). Pushes to `davidspr30/*` must use the GitHub noreply email (global git config carries it — a GH007 rejection means that regressed). Never `git clone` a second working copy on a machine that already has one — worktrees only (see the `worktree-mechanics` skill).
9. **Plan first, then fly: notice, not permission.** Anyone on the team may do any work David can, inside laws 1–8 (HQ D-072). Work bigger than a quick fix is planned with Claude first: goal and done-when, the record read, two or more designs with the simplest robust one picked, a written plan, a fresh-context stress test, a way to undo it. Before a step that is client-facing, live, money-touching or hard to undo, text David one line (what, where, when, plan link, undo) and proceed unless he answers stop. Ask David only what nothing on file answers, batched, each with a recommended answer. Only the David's-yes list in HQ D-072 waits for his yes; a doc that still says "wait for David" outside that list is stale: fix it.

### Files and conventions
- **Trackers stay lean.** Completed work moves to `archive/`, never accumulates inline. A stale line in a status file is a bug.
- `[CONFIRM]` = stated but unverified — never publish a flagged claim as fact. `[PLACEHOLDER]` = value pending — never ship one.
- The `## Captures` block (or `gh issue --label capture`) is the idea inbox: the title IS the thought, triaged at next session start, never open across two sessions.
- `reference/` directories hold immutable originals — never edit them.
- This repo was seeded by **trustflow-systems** (`.tfs.json` holds provenance). `/integrity` checks template drift both ways; `/sync-template` pulls canon updates; improvements made here that deserve to be canon get harvested at `/eod`. Repo-specific additions go in the project section below the markers, never inside a stamped section: drift reads a section edit as UPSTREAM until it is harvested or reverted.
<!-- tfs:end doctrine -->

<!-- tfs:begin type src=templates/client-vault/claude-section.md v=3 sha=8ad203fcb45f -->
## Repo conventions (client-vault type)

This is a document/decision vault for a client engagement — records first; build code lives in
its own repo.

- **Boundaries:** client PII and raw client data files NEVER go in git (the .gitignore blocks
  the common formats; `/integrity` spot-checks `git ls-files`). `99-internal-private/` is
  David-only: untracked, never shared, never screen-shared, and Claude does not read it
  (`.claude/settings.json` deny enforces this — do not weaken it).
- **Precedence ladder** when documents disagree: `docs/decisions.md` > PROJECT.md status block
  > everything else. A call digest or comms-log entry is a record of what was said at the
  time, not current truth.
- **Comms ritual:** every client touch (email/call/message, either direction) lands in
  `01-client/comms-log.md`, newest at bottom — date · time · channel · from → to · one
  paragraph of what it *means for us* · every commitment made, with its due date. Substantial
  calls get their own digest under `01-client/calls/`, cited from the log entry.
- **Hub = `PROJECT.md`** — the status block is rewritten (never appended) at each close-out:
  what changed, what's blocked, next milestone with an absolute date, next actions in priority
  order.
- **Session shape:** the universal start ritual orients (PROJECT.md, the newest decisions, the
  comms log, `git status`, `ListAgents`). End with `/file` (the vault's
  deep close-out: comms log → D-number → status rewrite → commit), then `/eod` for the
  universal tail (harvest, AGENTS.md, push) — /eod's tracker step is already satisfied by
  /file. If `/eod` runs without `/file` this session, its step 1 means: rewrite the PROJECT.md
  status block and check the comms log for this session's client touches.
- **Pre-send gate:** every client-facing document passes `/gate <path>` before it ships
  (`--deep` when priced, contractual, or a PDF). The draft file carries only the send text;
  internal apparatus (call guide, answer map, reviewer notes) lives in `<name>-internal.md`
  beside it. Client-facing text carries nothing the reader already knows or wrote: new
  information, the one ask, the one heads-up. On a free or fixed-scope job an out-of-scope ask
  gets "not part of this build; could be a separate paid project", never "later". A sent
  document is stamped `Lifecycle: SENT <date> (D-###, msg <id>)` and logged from the sent copy.
- **Research:** outside-LLM runs of the same prompt are filed beside ours under
  `04-technical/research_notes/` and reconciled in one dated convergence note (settled / open
  fork / dissent); the decision stays PROPOSED until the fork is answered.
- **Dates absolute** (YYYY-MM-DD), never relative. Client-facing register: no em-dashes, no
  internal shorthand, nothing priced or promised that decisions.md doesn't back.
- Directory map: `01-client/` comms + contacts + calls · `02-commercial/` pricing/contracts ·
  `03-discovery/` source material + digests · `04-technical/` design notes ·
  `99-internal-private/` David-only · `docs/` decisions + working docs · `archive/` superseded.
<!-- tfs:end type -->

## bespoke-contracting — project specifics

**Purpose:** Client vault for TrustFlow's engagement with Bespoke Contracting LLC (Tyler Coffey, Kansas City deck and outdoor-living builder): the simple brochure website build, the platform decision, every client touch, and the content kit; build code gets its own repo if the site is coded.

**Where truth lives**

| Question | Answer |
|---|---|
| What's the state / what's next? | `PROJECT.md` (status hub, rewritten at every close-out) |
| Why is it this way? | `docs/decisions.md` (D-###, newest first) |
| Where's the remote? | `Trust-Flow-AI/bespoke-contracting` (private) |

**Smoke checklist** (what `/smoke` runs here)
- `node <meta-repo>/scripts/check.mjs --repo .` reads PASS (meta-repo = `$TRUSTFLOW_SYSTEMS_HOME`, default `C:/Users/david/Desktop/Projects/MISC/TRUSTFLOW-SYSTEMS`)
- The `## Status — updated YYYY-MM-DD` line in PROJECT.md is dated within 7 days of the last working session
- The newest entry in `01-client/comms-log.md` is not older than the newest file under `01-client/` or `02-commercial/`
- Every file under `02-commercial/` that went to the client carries `Lifecycle: SENT <date> (D-###, msg <id>)`
- `git ls-files` shows nothing under `99-internal-private/` and no client data file (statements, exports, PII)
