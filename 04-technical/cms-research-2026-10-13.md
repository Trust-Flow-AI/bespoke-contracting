# Client-editable site stacks, fact-checked 2026-10-13

Six candidates researched against official pages only, each by one agent, then re-read by a skeptic. Prices and limits were read on 2026-10-13. This file answers the one question David's answers left open: **can a vibe-coded site give Tyler an editor that needs no GitHub account, for free?** Short answer: yes, three ways, and every one of them leaves a build pipeline (GitHub + Cloudflare) that only a developer can fix.

| Stack | Editor login without GitHub | Free tier that fits | Visual editing | Our build hours (first site) | Who gets the call later |
|---|---|---|---|---|---|
| **Squarespace Core** (Tyler's account) | yes (Squarespace account, Google sign-in) | none; Core $29/mo annual ($348/yr) or $39 monthly; Basic $19/$25 caps at owner + 1 contributor | Squarespace's own WYSIWYG; owner and Administrator edit everything; a "Website editor" role for a later helper | 12 to 20 h, no Claude Code on page assembly (copy, CSS, SEO still drafted by Claude) | nobody; Tyler or any Squarespace freelancer |
| **Astro + Sanity (Free)** | yes (Google, GitHub, or email+password) | $0 forever: 20 seats, 10k documents, 100 GB assets, hosted Studio free, 2 webhooks | form-based Studio + Publish → webhook rebuild (2 to 3 min); click-to-edit overlay needs SSR, skip it | 16 to 25 h (CMS wiring 4 to 6 h; the rest is the site + form) | us: GitHub repo + Cloudflare Pages build; content handoff via Studio invite works for anyone |
| **Astro + TinaCMS (TinaCloud Free)** | yes (TinaCloud account) | $0 forever, **2 users hard cap** (Tyler + one of us; a helper later means Team $24/project/mo) | contextual editing in Astro, but on `experimental_` APIs and needs an SSR adapter; every save = git commit + Cloudflare build | 10 to 20 h | us: build failures show "saved" to Tyler with no change live |
| **Astro + Keystatic Cloud** | yes (email+password or passkey) | free, 3 users per team; Pro from $10/mo | form-based admin with a WYSIWYG body field | 14 to 24 h, incl. a go/no-go spike on Cloudflare | us; Keystatic is 0.x and "experimental" per its README, keystatic.cloud served HTTP 500 during the read |
| **Decap Turbo / Sveltia / Pages CMS** | Decap Turbo yes (email), Pages CMS yes (email invite), **Sveltia no** | Turbo free = 1 site + 1 seat (public preview, EUR pricing, weeks old); Pages CMS hosted free tier | form editors with preview; no visual editing | 4 to 8 h on top of the site | us; Turbo is pre-release; the no-GitHub fallback (Netlify Identity + Git Gateway) is deprecated and Netlify-only |
| **Webflow via MCP** | yes (Webflow Editor role) | site plan with CMS ~$23 to $29/mo | Webflow Editor for content | research still running when this file was written; append its row | Tyler or any Webflow freelancer |

## Squarespace facts that settle the open questions
- **File upload on the Form block: yes**, no plan restriction found on any official page; requires reCAPTCHA on; up to 5 files per field, 10 MB each. Trial sites send no form emails (test after upgrade).
- **Roles:** the owner (Tyler, who starts the trial) invites an outside builder as Administrator; owner keeps ownership and the payment method; Administrators can change or cancel the plan and receive billing emails, so our admin logins come off after launch.
- **Domain:** a domain at Squarespace Domains connects to a new site from the domains dashboard without a transfer [CONFIRM where Tyler's is registered; asked in the staged reply].
- **Sign-in:** Squarespace accounts can be created with Google, so Tyler's Workspace identity works.

## Reading against David's four answers (2026-10-13)
1. **Product line:** both Squarespace and Astro+Sanity are repeatable. Squarespace's repeatable asset is the intake → content kit → assemble → handoff process (Claude does the first two). Astro+Sanity's is a code template plus a Sanity schema, which saves maybe 4 to 8 hours per later site but adds a pipeline per site.
2. **Tyler edits and hands off:** both satisfy it. Squarespace hands off to anyone; Sanity hands off content to anyone and code to a developer.
3. **No tail:** only Squarespace has none. Every coded option leaves GitHub + Cloudflare under someone's login with a build that can break.
4. **Hours are the only cost (Michael pays):** Squarespace 12 to 20 h, Astro+Sanity 16 to 25 h on the first site.

**Recommendation stands: Squarespace Core.** Runner-up if David wants the vibe-coded story anyway: Astro + Sanity, which is the only coded stack here that is mature, free with 20 seats, and lets Tyler log in with Google.
