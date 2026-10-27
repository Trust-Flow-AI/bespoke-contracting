<!-- tfs: src=templates/client-vault/PROJECT.md.tpl v=2 sha=46881c200ca1 -->
# bespoke-contracting — Client vault for TrustFlow's engagement with Bespoke Contracting LLC (Tyler Coffey, Kansas City deck and outdoor-living builder): the simple brochure website build, the platform decision, every client touch, and the content kit; build code gets its own repo if the site is coded.

**Client:** Bespoke Contracting LLC, Kansas City metro. Tyler Coffey, owner and builder (the only client contact). Home-based, about three years in business, insured ($1M general liability), not yet licensed as a GC.
**Deal shape:** a simple brochure website (about 6 pages, photos first) for bespokecontractingllc.com, built fast; **free to Tyler, TrustFlow's hours paid by Michael** (D-003); the pilot of a repeatable contractor-site offer. Tyler owns the accounts, pays the platform bill himself, must be able to edit the site afterward and hand it to someone else. No support tail on TrustFlow.
**Our side:** David fronts the client and makes the platform call; Eli builds; Michael pays the hours and is cc'd on the client threads.

---

## Status — updated 2026-10-27

Intake, platform (Webflow in Tyler's own workspace, D-004 update) and the funnel spec (D-007) are on record. **Scope is option A since 2026-10-20 (D-008): one Webflow page plus a free scheduler in Tyler's own Cal.com account, about 3 to 4 hours of Eli**; free to Tyler, Michael pays the hours (D-003). Content kit: `03-discovery/content-kit.md` (2026-10-22). **Live:** the one-page draft at https://bespoke-contracting.webflow.io/ (published Fri 2026-10-23 3:10 PM CT, card #3; the booking embed is a placeholder box until Tyler's Cal.com account exists; David has not reviewed it), and the 28-section multi-page preview at https://bespoke-contracting-preview.trustflowai.workers.dev/, which Eli emailed Tyler on 2026-10-20 10:27 AM CT (msg `1a159ecadaee94d6`), 90 minutes after D-008. Tyler likes that design and is compiling a page-by-page edit list against it, expected the week of 2026-10-26 (msg `1a17a09aa25833e8`). **Ruled 2026-10-27 (D-009):** free project, least possible time; Eli sends Tyler the one-page link on **Wed 2026-10-28** on the existing thread with David's text pasted in verbatim (David confirms the text at the 2026-10-27 hand-back with Eli); nothing else goes to Tyler before that; no in-person review; no re-widening; when the edit list lands, Eli drafts one reply (what is folded in, what is not) and David OKs it before it goes; edits plus reply stay inside D-008's 3 to 4 hours. **Next milestone: the Wed 2026-10-28 send (D-005 date kept).** Waiting on Tyler: the edit list; his Cal.com account and the access items Eli listed on 2026-10-20 (msg `1a15a46169235dfc`). Waiting on David: only the OK on Eli's reply once the list is in.

## Next actions
1. Eli, Wed 2026-10-28: send Tyler the staging link on the existing thread with David's text pasted verbatim (text in D-009 and on card #3); nothing added about scope.
2. Eli, when Tyler's edit list arrives: read it against the one page, draft the one reply (what is folded in, what is not: the project pages and anything outside the one-page scope), post it on card #3; David OKs before it goes. After the reply goes, take the workers.dev preview down.
3. Eli: keep the edits plus that reply inside the D-008 cap of 3 to 4 hours in all; say on card #3 if it will not fit.
4. Eli, once Tyler creates the Cal.com account: the scheduler per D-007 (content kit [CONFIRM] 6 on the free tier); the Freelancer plan on Michael's card is still [CONFIRM] (card #3).
5. At launch: point the Squarespace-registered domain at Webflow (A records + www CNAME), leave the Google Workspace MX records alone; the 20-minute edit walkthrough. The Google Business Profile answer is in David's 10/28 text (content kit item 12 closes with the send).

## Open questions
- Premium ($25/$39) is the plan with CMS + form photo upload; if Tyler balks at the price, Basic ($15/$25) works with static galleries and no upload. Decide only if he asks.
- Webflow transfer resets the form notification email and reCAPTCHA; one free client seat per site. Both go on the handoff checklist in `04-technical/` when the build starts.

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
