---
description: Commit staged changes with an accurate message
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git commit:*)
---
Running this command is authorization to commit. Do not push or change branches.

Review the staged diff (`git diff --staged`) and recent `git log` for repository commit conventions.

Write the commit subject as a short summary of the changes.

In the commit description, list related changes as bullets. Group each bullet around a specific fix or purpose, and describe only what the changes actually do.

Do not invent motivation, effects, or work that is not present in the diff. If the changes do not support a claim, leave it out. Follow repository commit conventions when they exist. Verify the subject and bullets match the staged diff before committing.

$ARGUMENTS
