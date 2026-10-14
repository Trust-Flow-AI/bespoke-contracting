<!-- tfs: src=templates/client-vault/PROJECT.md.tpl v=2 sha=46881c200ca1 -->
# bespoke-contracting — Client vault for TrustFlow's engagement with Bespoke Contracting LLC (Tyler Coffey, Kansas City deck and outdoor-living builder): the simple brochure website build, the platform decision, every client touch, and the content kit; build code gets its own repo if the site is coded.

**Client:** Bespoke Contracting LLC, Kansas City metro. Tyler Coffey, owner and builder (the only client contact). Home-based, about three years in business, insured ($1M general liability), not yet licensed as a GC.
**Deal shape:** a simple brochure website (about 6 pages, photos first) for bespokecontractingllc.com, built fast; **free to Tyler, TrustFlow's hours paid by Michael** (D-003); the pilot of a repeatable contractor-site offer. Tyler owns the accounts, pays the platform bill himself, must be able to edit the site afterward and hand it to someone else. No support tail on TrustFlow.
**Our side:** David fronts the client and makes the platform call; Eli builds; Michael pays the hours and is cc'd on the client threads.

---

## Status — updated 2026-10-14 (end of day)

Opened at the 2026-10-08 meeting. Tyler answered all 12 pre-build questions, sent 6 testimonials, project notes and the photo zip on 2026-10-13 (digest: `03-discovery/2026-10-13-tyler-intake-answers.md`). On 2026-10-12 he asked what platform the site runs on and what it costs. David ruled the shape (D-003, 2026-10-13: product pilot, free to Tyler, self-edit and hand-off, no tail), then "b" (D-004, 2026-10-14: site #5 must be mostly Claude-built), then **Webflow in Tyler's own workspace on the Premium plan (D-004 update, 2026-10-14)**. Facts behind it: `04-technical/cms-research-2026-10-13.md`. The reply to Tyler went out 2026-10-14 5:18 PM CT (msg `1a13c7e9749ae882`); we wait on his answer about where the domain is registered. Next milestone: TrustFlow's Webflow workspace open and the MCP connected (card #4), target 2026-10-15.

## Next actions
1. Eli (David's ruling 2026-10-14): open TrustFlow's Webflow workspace (Freelancer plan, $16/mo yearly or $24 monthly, needed to stage more than 2 pages, bill the client and transfer a site with an active plan) and connect the Webflow MCP server to Claude Code (board card #4). The plan bills TrustFlow's business card (Michael). Account creation and the card are a person's job, not Claude's.
3. Eli: pull the photo zip + logos into the shared drive and write `03-discovery/content-kit.md` from the paste-in prompt on board card #2 (not blocked).
4. Eli: build the site in Webflow from the content kit (board card #3: Claude Code + Webflow MCP scaffold, Designer polish, CMS for projects + testimonials, form with photo upload, then client payment + transfer to Tyler).
5. Answer Tyler's Google Business Profile question (hide the home address: a service-area business can) when the site goes live.

## Open questions
- Where is bespokecontractingllc.com registered (Squarespace Domains after the Google Domains move, or elsewhere)? Asked in the draft reply.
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
