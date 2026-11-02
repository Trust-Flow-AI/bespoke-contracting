---
name: handoff-kit
description: How to hand a build or a week of coverage to a teammate's Claude Code session so it runs without you — brief on a branch, kickoff prompt, recon map, break-it pass, sandbox shipped, board card made, re-runnable kit. Use when handing work to Eli, Aaron or a cover session, or when a reviewer steps back.
---
<!-- tfs: src=universal/skills/handoff-kit/SKILL.md v=2 sha=79cba65c5b5b -->

# Handoff kit

A handoff is a kit, not a conversation. Eight parts; skip one and the lesson that earned it
comes back (sources: trustflow-systems D-032).

1. **One source of truth on a branch:** `docs/<topic>/BRIEF.md` — scope, what done looks like,
   the rails, who rules what. The handoff email or card points at it; nothing is pasted, so
   there is one copy (genx-fire-sprinkler D-006).
2. **A kickoff prompt** the assignee pastes into their own session:
   `docs/<topic>/KICKOFF-PROMPT.md` with staged notices ("text David one line here, then
   continue"; doctrine law 9), a hard stop only for items on the David's-yes list (HQ D-072),
   hard limits, the forbidden commands by name (the production deploy, the live-store write),
   and the finish line in one sentence. The prompt makes Claude the assignee's design partner:
   it reads the record first, offers designs with trade-offs, and pushes back.
3. **A recon map** of the repo for the work: `docs/<topic>/recon/` with file:line references for
   everything the kit touches, so the assignee's session reads instead of guessing.
4. **A break-it pass:** before the kit goes, a fresh agent with no context follows the prompt
   cold, runs the commands, and reports where it stalls. Fix those first.
5. **Sandbox shipped, not described:** the second deploy target, its config and its own deploy
   script are in the kit (a second Worker with no routes, KV or secrets; a preview branch),
   never "set one up like production" (aek-new-site, 2026-10-01).
6. **Re-runnable:** every kit script runs its battery before any irreversible step, each step
   is idempotent, and a half-applied run can be rerun. The Watermark unpack kit died on a path
   with a space and its last three steps ran by hand (2026-10-14).
7. **The board card** for the assignee is created in the same session the handoff goes
   (`gh issue create --label task`, an owner, a due date). A handoff that lives only in email is
   invisible on the board (genx-fire-sprinkler, 2026-10-14).
8. **When someone steps back** (a reviewer, a cover), grep every tracker, plan and brief for
   lines that still wait on them ("once X agrees", "for X to confirm") and rewrite each, or the
   gate survives in the docs (aek-new-site, 2026-10-09).

A week of coverage is the same kit at repo scale: ground rules by name, one card per handoff, a
daily line from the cover, and one line to David before any write on a client's live system
(doctrine law 3; Trustflow-OPs D-060 and D-063).
