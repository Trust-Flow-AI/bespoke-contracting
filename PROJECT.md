<!-- tfs: src=templates/client-vault/PROJECT.md.tpl v=2 sha=46881c200ca1 -->
# bespoke-contracting — Client vault for TrustFlow's engagement with Bespoke Contracting LLC (Tyler Coffey, Kansas City deck and outdoor-living builder): the simple brochure website build, the platform decision, every client touch, and the content kit; build code gets its own repo if the site is coded.

**Client:** Bespoke Contracting LLC, Kansas City metro. Tyler Coffey, owner and builder (the only client contact). Home-based, about three years in business, insured ($1M general liability), not yet licensed as a GC.
**Deal shape:** a simple brochure website (about 6 pages, photos first) for bespokecontractingllc.com, built fast; **free to Tyler, TrustFlow's hours paid by Michael** (D-003); the pilot of a repeatable contractor-site offer. Tyler owns the accounts, pays the platform bill himself, must be able to edit the site afterward and hand it to someone else. No support tail on TrustFlow.
**Our side:** David fronts the client and makes the platform call; Eli builds; Michael pays the hours and is cc'd on the client threads.

---

## Status — updated 2026-10-19

Opened at the 2026-10-08 meeting. Tyler answered all 12 pre-build questions, sent 6 testimonials, project notes and the photo zip on 2026-10-13 (digest: `03-discovery/2026-10-13-tyler-intake-answers.md`). Platform ruled: **Webflow in Tyler's own workspace, Premium plan** (D-004 update); job shape: free to Tyler, Michael pays the hours (D-003). Domain at Squarespace, email on Google Workspace. **First draft link to Tyler by Wed 2026-10-28** (D-005, a client commitment; Eli, card #3). Estimate-booking funnel is in the free build, the ballpark price tool is out (D-006). **2026-10-18:** Tyler sent the full funnel spec (msg `1a14d6c4c312a80a`; digest `03-discovery/2026-10-18-tyler-booking-funnel-spec.md`): the fields, an optional soft-worded budget question, **no automatic budget cutoffs for now**, 1-hour visits, per-weekday windows plus Saturdays, no Sundays, 24 hours' notice, 45-minute buffer, Google Calendar busy blocks (D-007). He agrees the calculator is a later, separate project. **Waiting on David:** send the thanks-and-confirmation draft on the thread (draft `r4761202033992996896`). Nothing waiting on Tyler. Michael's budget is open-ended but scope stays tight; no revision limit on record (David's call).

## Next actions
1. David: send the reply draft to Tyler (confirms the funnel rules, asks nothing new). 2 minutes.
2. Eli: open TrustFlow's Webflow workspace (Freelancer plan, $16/mo yearly or $24 monthly) and connect the Webflow MCP server to Claude Code (card #4). The plan bills TrustFlow's business card (Michael). Account creation and the card are a person's job, not Claude's.
3. Eli: pull the photo zip + logos into the shared drive and write `03-discovery/content-kit.md` from the paste-in prompt on card #2.
4. Eli: build the site in Webflow from the content kit (card #3), funnel per D-007 (form with no budget gate; scheduler with per-day windows, 24 h notice, 45-min buffer, calendar busy blocks), first-draft staging link to Tyler by Wed 2026-10-28. Eli also owns the GenX demo line due Tue 2026-10-21 (genx-fire-sprinkler#2), which comes first.
5. At launch: point the Squarespace-registered domain at Webflow (A records + www CNAME), leave the Google Workspace MX records alone; answer Tyler's Google Business Profile question (hide the home address: a service-area business can).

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
