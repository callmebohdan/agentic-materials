# General task prompt

Use for everyday, non-software tasks with the `0xtask` skill. The template uses Codex syntax; in Claude Code, replace the first line with `/0xtask`.

```text
$0xtask

Task: [what you want done]
Outcome: [desired result or acceptance criteria | infer from task | none]
Context: [relevant background or current state | none]
Scope: [areas to include or exclude | infer from task | none]
Constraints: [requirements or limits | none]
Format: [output format or style | infer from task | none]
Verification: [specific checks or evidence | choose what fits | none]
```

Replace the `Task` placeholder. Fill other fields only when they add useful information. An unchanged placeholder or `none` means no extra input: use the task and available context, and infer reasonable defaults. Ask only if a missing detail could materially change the result.
