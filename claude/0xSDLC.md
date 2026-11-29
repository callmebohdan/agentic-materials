# 0xSDLC (Claude Code)

## When to use 0xSDLC

- Use 0xSDLC only when the repository's instructions require it and the task is software work.
- Before a substantial change, explain why an active Autopilot run is required: it records the task scope and routes work through the repository's planned phases and verification instead of an ad hoc edit.
- Check that the required skills and shared runtime are installed:
  - Claude Code skills: `~/.claude/skills/0xsdlc-autopilot/SKILL.md` and `~/.claude/skills/0xsdlc-agent/SKILL.md` (or the equivalent project/plugin skill locations).
  - Shared runtime: `$0XSDLC_AGENTS_HOME` when set; otherwise `~/.agents/0xsdlc` (`%USERPROFILE%\.agents\0xsdlc` on Windows). Check for `0xSDLC-autopilot/autopilot.md` and `scripts/0xSDLC.py`.
- If installed, tell the user to invoke `/0xsdlc-autopilot` at the Claude Code prompt with the target repository as the working directory. The installed skills require explicit user invocation, so wait for the user to start the run before substantial work. For a single phase, use `/0xsdlc-agent <phase>`.
- If a required skill or runtime is missing, say which component is missing and that it must be installed before proceeding. Point to the [0xSDLC installation guide](https://github.com/callmebohdan/0xSDLC/blob/main/docs/install.md). Ask before running the installer or upgrading an existing installation.

## Route the task

- Substantial feature, bug fix, refactor, or multi-file change: `/0xsdlc-autopilot` (full route).
- Investigating a symptom without changing code: use read-only `diagnose` mode.
- Assessing a repository or proposal without implementation: use read-only `assessment` mode.
- A single phase: `/0xsdlc-agent` with `specify`, `audit`, `design`, `plan`, `implement`, `fix`, `test`, `review`, `quality-control`, or `verify`.
- Typo, isolated test, or obvious local fix: no run needed; keep the process proportional.
- If 0xSDLC does not cover the task (release, deploy, operations, or non-software work), say so and proceed normally.

For explicit CLI preparation, use `--mode diagnose` or `--mode assessment`. In Claude Code chat, state the intended mode when preparing the Autopilot route.

For browser checks, use Claude's built-in browser pane, not Claude in Chrome.
