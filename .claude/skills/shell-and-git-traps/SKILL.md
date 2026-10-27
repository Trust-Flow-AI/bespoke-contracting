---
name: shell-and-git-traps
description: The shell and git traps that have bitten TrustFlow sessions on the Windows workstation and the Linux boxes — patching files, pipes that hide failures, exit codes that lie, stacked-PR merges, long paths. Use before writing a patch script, a one-liner that edits a record, a pipeline with && or |, or a multi-branch merge.
---
<!-- tfs: src=universal/skills/shell-and-git-traps/SKILL.md v=1 sha=9a5f332c2bfd -->

# Shell and git traps

One line per trap, with the fix. Each one cost a real session (sources: trustflow-systems
D-032).

## Editing files

- **Never patch with `node -e` or `sed` when the text carries backslashes, backticks, `$` or
  apostrophes.** Inside double-quoted bash, backticked text runs as a command and vanishes; a
  heredoc halves doubled backslashes. Write the patch as a script file (the Write tool, or a
  quoted heredoc `<<'EOF'`) with asserted anchors, make each step idempotent, then diff before
  committing.
- **`String.replace` with a string replacement** expands `$'`, `` $` `` and `$&` (a Windows lock
  file named `~$x` did it; three files garbled, restored from git the same hour). Use a function
  replacer or split/join.
- **`node --check` every touched script** inside the patch itself, not later.
- **Bash commands over about 8 KB die with an EOF error.** Put long content in a file.

## Pipes and exit codes

- **Never pipe a check whose exit code matters** (`check.mjs | tail`, `tests | head`): the pipe
  returns the last command's status and the FAIL is swallowed. Run it bare, or `set -o pipefail`.
- **`grep -c` exits 1 on a zero count** and kills an `&&` chain: `grep -c … || true`.
- **A tool can exit 0 having done nothing** (`hf download` with no files). Verify by file size
  or count, never by exit code alone.
- **`pkill -f <pattern>` matches its own SSH session** when the pattern appears in the command
  line. Kill by pid list.

## Git

- **Re-fetch right before acting on a review or merging:** the author may have merged between
  the review and the request. Check the target branch first and never merge twice.
- **After squash-merging the lower PR of a stack,** merging `main` into the upper branch (even
  with `-X ours`) can silently duplicate lines. `git diff --stat <old-head> HEAD` must be empty
  before building on it.
- **Two sessions in one repo take the same D-number.** Pull and re-read the newest number
  immediately before writing (`/eod` step 2).
- **Long fixture paths fail under a deep scratchpad path on Windows.** Use a short path and
  `git -c core.longpaths=true` for worktrees and clones.
- **A worktree `git worktree remove` cannot delete** ("Filename too long") is still
  deregistered; clear the folder with robocopy (see `worktree-mechanics`).
