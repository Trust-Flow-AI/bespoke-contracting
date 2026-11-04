<!-- tfs: src=templates/client-vault/PROJECT.md.tpl v=2 sha=46881c200ca1 -->
# bespoke-contracting — Client vault for TrustFlow's engagement with Bespoke Contracting LLC (Tyler Coffey, Kansas City deck and outdoor-living builder): the simple brochure website build, the platform decision, every client touch, and the content kit; build code gets its own repo if the site is coded.

**Client:** Bespoke Contracting LLC, Kansas City metro. Tyler Coffey, owner and builder (the only client contact). Home-based, about three years in business, insured ($1M general liability), not yet licensed as a GC.
**Deal shape:** a simple brochure website (about 6 pages, photos first) for bespokecontractingllc.com, built fast; **free to Tyler, TrustFlow's hours paid by Michael** (D-003); the pilot of a repeatable contractor-site offer. Tyler owns the accounts, pays the platform bill himself, must be able to edit the site afterward and hand it to someone else. No support tail on TrustFlow.
**Our side:** David fronts the client and makes the platform call; Eli builds; Michael pays the hours and is cc'd on the client threads.

---

## Status — updated 2026-11-04 17:28 CT

**Scope has been Eli's call since 2026-11-04 (D-011).** He picks the cheapest path to launch, tells David in one line and sends Tyler the link. D-009's least-possible-time rule still holds, and so does D-003: free to Tyler, Michael pays the hours. Tyler sent his page-by-page edits on 2026-11-01 (msgs `1a195aa3c19372b3` and `1a1959f300bdcdc8`). He likes the multi-page design and structure and wants to keep it. Before launch he wants an updated preview, so he can check the photos and city labels on his phone and test the estimate form. **Eli sent him that preview on 2026-11-04 at 3:51 PM CT** (msg `1a1a88c2c11e60a1`), with the edits applied across the multi-page site: the public calendar is gone, project locations show the city only, and the firepit project stays hidden until Tyler says otherwise. Not on file: which build goes live (that multi-page site, or D-008's one Webflow page per the D-004 update) and on which platform [CONFIRM — Eli, D-011]. **Next milestone: launch, no date on file.** Waiting on Tyler, all asked 2026-11-04: the dropdown option lists (project type, timeline), a read of the privacy page, and a check of the preview on his phone. Waiting on David: nothing.

## Next actions
1. Tyler (asked 2026-11-04, msg `1a1a88c2c11e60a1`): send the dropdown option lists for project type and timeline, read the privacy page, and check the preview on his phone.
2. Eli: swap in the dropdowns and fix anything Tyler flags. Tell David in one line which build and which platform go live (D-011), and note it here.
3. Eli, before launch: check that Tyler granted the access asked for on 2026-10-20 (msg `1a15a46169235dfc`): Google Business Profile, the domain held at Squarespace, GA4 and Search Console. When the domain moves, leave the Google Workspace MX records alone.
4. Eli, at launch: the 20-minute edit walkthrough, so Tyler can edit the site himself and hand it on.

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
