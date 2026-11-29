---
description: Prepare a focused pull request
---
Prepare a focused pull request that follows the repository's conventions.

- Confirm the intended target branch from the task, existing PR context, or repository workflow. Do not guess if it is unclear.
- Write a concise title that summarizes the change.
- Use the repository's labels, assignees, reviewers, and draft-status conventions when they are clear. Do not guess or assign people without a clear instruction.
- Link the relevant issue or task when one is provided.
- Structure the description with these headings when useful:

## Problem
Describe the problem or need, using the task context or observable behavior.

## Solution
Summarize the changes made to address it.

## Impact
Explain the user-visible or system-level effect, including relevant behavior or compatibility changes.

## Tests
List checks actually run and their results. State when relevant checks were not run; do not imply they passed.

## Result
State the concrete outcome or deliverable. Combine or omit this heading if it would repeat the Impact section.

Include only information supported by the task and changes. Do not invent motivation, results, or impact. Mention limitations or follow-up work when relevant. Show me the draft and ask before opening the PR.

$ARGUMENTS
