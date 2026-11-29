# 0xSDLC Autopilot task prompt

Use for software engineering work routed through the `0xsdlc-autopilot` skill. The template uses Codex syntax; in Claude Code, replace the first line with `/0xsdlc-autopilot`.

```text
$0xsdlc-autopilot

Task: [what you want done]
Outcome: [desired result or acceptance criteria | infer from task | none]
Context: [relevant background, current behavior, or evidence | none]
Scope: [areas to include or exclude | infer from task or repository | none]
Constraints: [requirements or limits | none]
Environment: [language, framework, toolchain, or platform | infer from repository | none]
Verification: [specific checks or evidence | let Autopilot choose | none]
```

Replace the `Task` placeholder. Fill other fields only when they add useful information. An unchanged placeholder or `none` means no extra input: use the task and repository context, and infer reasonable defaults. Ask only if a missing detail could materially change the work. Let the installed 0xSDLC workflow determine its phases and suitable checks; report only checks actually run.
