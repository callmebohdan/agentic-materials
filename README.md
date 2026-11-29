# agentic-materials

Instructions, commands, and skills for Claude Code and Codex.

## Layout

```text
claude/
  CLAUDE.md                  global rules for Claude Code
  0xSDLC.md                  0xSDLC routing rules (imported from CLAUDE.md)
  settings-instructions.md   text for Settings -> Instructions (claude.ai, Desktop)
  commands/                  /commit, /pr, /pr-review
codex/
  AGENTS.md                  generic global coding rules for Codex
  0xSDLC.md                  conditional 0xSDLC routing rules, read by AGENTS.md
  custom-instructions.md     generic response preferences for Codex
  instructions/              commit, pull-request, review
```

## Install (Windows)

| File | Destination |
|---|---|
| `claude/CLAUDE.md` | `%USERPROFILE%\.claude\CLAUDE.md` |
| `claude/0xSDLC.md` | `%USERPROFILE%\.claude\0xSDLC.md` (imported by `CLAUDE.md`) |
| `claude/commands/*.md` | `%USERPROFILE%\.claude\commands\` |
| `claude/settings-instructions.md` | paste into Settings -> Instructions |
| `codex/AGENTS.md` | merge into `%USERPROFILE%\.codex\AGENTS.md`; keep personal environment rules local |
| `codex/0xSDLC.md` | `%USERPROFILE%\.codex\0xSDLC.md` (conditional companion to `AGENTS.md`) |
| `codex/custom-instructions.md` | paste into Codex custom instructions, if available in your client |

Codex CLI loads global instructions from `~/.codex/AGENTS.md` and applicable repository `AGENTS.md` files from the repository root down to the current directory. No Claude-style `@file` import is documented for Codex `AGENTS.md`; install the companion `0xSDLC.md` next to the global file so `AGENTS.md` can direct Codex to read it only when the repository requires 0xSDLC. See the [Codex prompting guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide).

The 0xSDLC skills and shared runtime are separate from these instruction files. If a required component is missing, follow the [0xSDLC installation guide](https://github.com/callmebohdan/0xSDLC/blob/main/docs/install.md) before starting a route; ask before running its installer or upgrading an existing install.

Restart the Claude Code session after changing its files.

## Where to put what

| What | Where |
|---|---|
| Response style for Codex chats | `codex/custom-instructions.md` |
| Coding rules for all Codex repositories | `codex/AGENTS.md`, merged into `~/.codex/AGENTS.md` |
| Codex 0xSDLC routing | `codex/0xSDLC.md`, installed next to `~/.codex/AGENTS.md` |
| Personal OS, shell, or browser preferences | local `~/.codex/AGENTS.md`; keep out of this public repo |
| Response style for Claude chats | Settings -> Instructions (keep generic) |
| Who you are: role, stack, hardware | memory |
| Behavior within one topic | Project instructions |
| Coding rules for all Claude repositories | `~/.claude/CLAUDE.md` |
| Build/test/layout of one repository | `AGENTS.md` or `CLAUDE.md` in that repository |
| Repeatable procedure | `~/.claude/commands/<name>.md` |
| Multi-step logic with its own trigger | `~/.claude/skills/<name>/SKILL.md` |
| Hard prohibition (secrets, `.env`) | `permissions.deny` in `settings.json` |
| Automatic action after edits | hooks in `settings.json` |

Keep personal Claude parts in separate files imported with `@file` so the main `CLAUDE.md` stays generic. Keep shared rules in sync between Claude and Codex by hand.

## Planned

- Lightweight skill for non-code tasks (separate from 0xSDLC).
- Project-level `CLAUDE.md` templates for C++ / Objective-C repositories.
- `permissions.deny` for secrets and `clang-format` hook.
