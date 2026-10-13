<!-- tfs: src=templates/client-vault/PROJECT.md.tpl v=2 sha=46881c200ca1 -->
# bespoke-contracting — Client vault for TrustFlow's engagement with Bespoke Contracting LLC (Tyler Coffey, Kansas City deck and outdoor-living builder): the simple brochure website build, the platform decision, every client touch, and the content kit; build code gets its own repo if the site is coded.

**Client:** Bespoke Contracting LLC, Kansas City metro. Tyler Coffey, owner and builder (the only client contact). Home-based, about three years in business, insured ($1M general liability), not yet licensed as a GC.
**Deal shape:** a simple brochure website (about 6 pages, photos first) for bespokecontractingllc.com, built fast and cheap; Tyler owns the accounts, pays the recurring platform bill himself, and must be able to edit the site afterward without us. Alternative on his side: no site at all (he has only a Google Business Profile today). Build fee: [CONFIRM] what David agreed on 2026-10-08.
**Our side:** David fronts the client and makes the platform call; Eli builds; Michael is cc'd on the client threads.

---

## Status — updated 2026-10-13

Opened at the 2026-10-08 meeting. Tyler answered all 12 pre-build questions, sent 6 testimonials, project notes and the photo zip on 2026-10-13 (digest: `03-discovery/2026-10-13-tyler-intake-answers.md`). On 2026-10-12 he asked what platform the site runs on and what it costs, because he wants the accounts under Bespoke and the ability to edit it himself. **Blocked on David's platform ruling** (D-001 PROPOSED: Squarespace Core in Tyler's account; the coded-site alternative is weighed in `04-technical/platform-options-2026-10-13.md`). A reply to Tyler is drafted in Gmail under the Squarespace option and waits on that ruling. Next milestone: reply sent and Tyler's Squarespace site started, target 2026-10-14.

## Next actions
1. David rules on the platform (D-001), sends the staged reply to Tyler, files the message id here (board card #1).
2. Eli pulls the photo zip + logos into the shared drive and writes `03-discovery/content-kit.md` from the paste-in prompt on board card #2.
3. Eli builds the site once Tyler's account exists (board card #3, blocked on 1).
4. Answer Tyler's Google Business Profile question (remove the home address from the listing?) when the site goes live; a service-area business can hide its address.

## Open questions
- Where is bespokecontractingllc.com registered (Squarespace Domains, after the Google Domains move, or elsewhere)? Asked in the staged reply.
- Does the Squarespace Form Block offer a file-upload field on the Core plan? Tyler wants an optional photo upload on the inquiry form. Check inside the account; fall back to an embedded Tally form.
- Build fee and payment terms as agreed on 2026-10-08: not on file. [CONFIRM] with David.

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
