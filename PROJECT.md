<!-- tfs: src=templates/client-vault/PROJECT.md.tpl v=2 sha=46881c200ca1 -->
# bespoke-contracting — Client vault for TrustFlow's engagement with Bespoke Contracting LLC (Tyler Coffey, Kansas City deck and outdoor-living builder): the simple brochure website build, the platform decision, every client touch, and the content kit; build code gets its own repo if the site is coded.

**Client:** Bespoke Contracting LLC, Kansas City metro. Tyler Coffey, owner and builder (the only client contact). Home-based, about three years in business, insured ($1M general liability), not yet licensed as a GC.
**Deal shape:** a simple brochure website (about 6 pages, photos first) for bespokecontractingllc.com, built fast; **free to Tyler, TrustFlow's hours paid by Michael** (D-003); the pilot of a repeatable contractor-site offer. Tyler owns the accounts, pays the platform bill himself, must be able to edit the site afterward and hand it to someone else. No support tail on TrustFlow.
**Our side:** David fronts the client and makes the platform call; Eli builds; Michael pays the hours and is cc'd on the client threads.

---

## Status — updated 2026-10-13 (end of day)

Opened at the 2026-10-08 meeting. Tyler answered all 12 pre-build questions, sent 6 testimonials, project notes and the photo zip on 2026-10-13 (digest: `03-discovery/2026-10-13-tyler-intake-answers.md`). On 2026-10-12 he asked what platform the site runs on and what it costs. David ruled the shape of the job on 2026-10-13 (D-003: product pilot, free to Tyler, Tyler self-edits and hands off, no tail). The platform options were fact-checked against official pages the same day (`04-technical/cms-research-2026-10-13.md`): Squarespace Core is the recommendation (D-001, still PROPOSED); Astro + Sanity is the runner-up if David wants the coded path. On 2026-10-14 David ruled "b" (site #5 must be mostly Claude-built), which takes Squarespace off the table as the product (D-004); **Webflow in Tyler's own workspace, Premium plan, is now the proposal and waits on David's yes.** The Squarespace reply draft in Gmail (`r-5587051635404152048`) is stale; the Webflow version is written at `01-client/drafts/2026-10-14-tyler-platform-reply-webflow.md` and becomes the Gmail draft on his yes. Next milestone: ruling made and reply sent, target 2026-10-14.

## Next actions
1. David: say yes to Webflow (Tyler's workspace, Premium plan) or name what still bothers him. On yes: the Webflow reply becomes the Gmail draft, the Squarespace draft is deleted, David sends, the message id goes in the comms log, D-004 flips to active (board card #1).
2. Eli: pull the photo zip + logos into the shared drive and write `03-discovery/content-kit.md` from the paste-in prompt on board card #2 (not blocked on the ruling).
3. Eli: build the site once Tyler's account exists (board card #3, blocked on 1).
4. Answer Tyler's Google Business Profile question (hide the home address: a service-area business can) when the site goes live.

## Open questions
- Where is bespokecontractingllc.com registered (Squarespace Domains after the Google Domains move, or elsewhere)? Asked in the staged reply.
- Webflow-via-MCP row of the research was still running at close-out; append it to `04-technical/cms-research-2026-10-13.md` when it lands (it does not change the recommendation).

## Vault map
- `CLAUDE.md` — how to work in this vault: boundaries, precedence ladder, rituals. Read first.
- `01-client/` — comms log, contacts, calls/
- `02-commercial/` — pricing, contracts, proposals
- `03-discovery/` — source material + digests
- `04-technical/` — architecture + design notes
- `docs/decisions.md` — numbered `D-###` log (newest first)
- `99-internal-private/` — David-only. Never shared, never screen-shared, not read by Claude.

**Rule:** every working session updates the comms log, the decision log, and this status
block. Records are a byproduct of work, not a chore.
**Rule:** this vault pushes to its private remote only; client statements and raw client data
never go in git; `99-internal-private/` stays untracked. Tyler's photos and logo files live in
the TrustFlow shared drive under `Bespoke Contracting/`, never in this repo.
