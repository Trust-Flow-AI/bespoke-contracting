# Platform options for the Bespoke site — 2026-10-13

The question (Tyler, 2026-10-12): what platform, what ongoing cost, accounts under Bespoke, he pays, we get a login, he can edit it himself or hand it to someone else later. David's constraint (2026-10-13): quick and cheap, and he wants to be able to build with Claude Code **and** let Tyler change text without GitHub, a terminal or Claude Code.

There is no option that is fully both. Each one trades one of the two away. Recommendation first.

## Option 1 — Squarespace Core, Tyler's own account (recommended)
- **Fit:** Tyler owns everything, pays Squarespace directly, invites david@ and elijah@ as Administrator contributors, edits text / photos / testimonials in place afterward, and any freelancer can maintain it. Squarespace Domains is where Google Domains moved, so his domain is probably already there [CONFIRM where it is registered]; Google Workspace email is unaffected.
- **Cost to Tyler:** Core plan $29/mo billed yearly, $39/mo month to month (read from squarespace.com/pricing on 2026-10-13; the four plans are Basic $19/$25, Core $29/$39, Plus $49/$65, Advanced $99/$139). Plus the domain renewal he already pays. Basic ($19/$25) might do for a brochure site; Core is the safe pick for galleries and a form. [CONFIRM: which plan exactly, once inside his account.]
- **What we lose:** no Claude Code on the build. The site is assembled by hand in the Squarespace editor (Eli, roughly 6 to 10 hours for 6 pages once the content kit exists). Claude Code still does the content kit: sitemap, all copy, photo shortlist, testimonials, SEO, schema.
- **Unknowns:** whether the Form Block offers a file-upload field on this plan (sources disagree); fallback is an embedded Tally form (free, uploads, emails Tyler). Support tail on us: none.

## Option 2 — Coded static site (Astro) + a Git-backed visual editor (TinaCMS or Keystatic), Cloudflare Pages
- **Fit:** we vibe-code the whole site in Claude Code; content lives as Markdown/JSON in the repo; Tyler edits through a visual admin page (text, testimonials, gallery entries) that commits to GitHub for him. Hosting is free on Cloudflare Pages. Inquiry form = a Pages Function + Resend (we already run Resend for Pure Light) or an embedded Tally form.
- **Cost to Tyler:** about $0/mo plus the domain. Our build time is lower for the pages themselves (Claude Code), higher for the wiring.
- **What we lose:** ownership gets messy. Tyler would need a GitHub account (to own the repo), a Cloudflare account, and a Tina Cloud or Keystatic Cloud account; whether the editor's free tier lets him sign in without GitHub needs verifying before promising [CONFIRM]. "Have someone else work on it" means a developer, not any web freelancer. Every editor hiccup is our support call, for years, on a job priced to be cheap.

## Option 3 — Webflow (the "both" compromise)
- Claude Code can drive Webflow through its MCP server, and Tyler edits content in Webflow's Editor mode; CMS site plan about $23 to $29/mo. The MCP build path is immature for a from-scratch site and Webflow is a steeper tool for Tyler than Squarespace. Not recommended for this job.

## What was set aside
WordPress (Tyler-editable and codeable, but an update/security tail and a heavier stack than a 6-page brochure needs); Google Sites (free with his Workspace, too plain for a premium brand); Framer (Tyler-editable, not Claude Code).

## Recommendation
Option 1. It answers every line of Tyler's email with "yes", keeps the job cheap and finished, and leaves no support tail. The cost is that this one site is built in an editor, not in Claude Code; the content kit is where Claude earns its keep. If David wants the vibe-coded path anyway, Option 2 is the one to take, and the reply draft to Tyler changes (platform, cost, and the accounts he has to open).
