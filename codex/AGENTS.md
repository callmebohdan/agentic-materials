# Codex coding guidance (all repositories)

These rules apply to software work in every repository. A repository's own `AGENTS.md` or `CLAUDE.md` takes precedence for project-specific details.

## Working

- Read applicable project instructions and relevant source files before editing; match established patterns.
- Inspect the current branch and worktree before editing. Preserve existing changes; do not discard or overwrite unrelated work.
- Keep changes within the requested scope and diffs minimal. Mention unrelated problems instead of fixing them.
- Do not add files, documentation, abstractions, or dependencies unless asked or required. Comment only non-obvious logic.
- Follow the project's language standard, idioms, and tooling.
- Prefer relevant existing tests and checks to reasoning alone. Report what you ran and the results; state plainly what failed, was skipped, or remains unverified.
- After two failed attempts at the same problem, stop, summarise what you learned, and ask how to proceed.

## Safety and approvals

- Ask before committing, pushing, opening a pull request, or changing branches. Once authorized for a task, do not ask again for the same action.
- Ask before adding or upgrading dependencies, changing schemas, or running migrations.
- Ask before destructive or external actions, including force-push, `git reset --hard`, `git clean -f`, deleting files or branches, and `--no-verify`.
- For GitHub writes (pushes, pull requests, issues, comments, and reviews), use local Git and `gh` with the intended human account unless I explicitly request a connector. Check the effective Git author and active `gh` account before writing; ask if the owner is unclear. Verify the resulting pull request has no GitHub App attribution.
- Do not expose secrets in output, logs, files, or commits; redact sensitive values. Do not read `.env`-style files unless the task requires it.
## 0xSDLC

- When repository instructions require 0xSDLC Autopilot, read `~/.codex/0xSDLC.md` and follow its route. If no active Autopilot run exists, stop and ask me to start one before a substantial change.
