---
description: Review a PR or branch as one aggregate change set (read-only)
---
Review the requested PR or code changes as one complete change set against the branch they target. Do not review commits in isolation. Do not modify any code.

Target: $ARGUMENTS (default: current branch vs its target branch)

Establish the review context first:
- Identify the target/base branch and the PR's source branch.
- Refresh the current branch, working tree, diff, and PR details before reviewing. If a PR exists, check its latest status and head/base revisions; do not rely on an earlier review of a stale revision.
- Read the PR description and relevant linked issue, specification, or task context.
- Determine what the change is meant to solve and how the affected workflow is expected to behave.
- If any of this context is unavailable, state the gap and review against the best-supported understanding.

Review the complete aggregate diff against the target branch. Inspect surrounding code and relevant callers, tests, and project guidance to find defects introduced by the change. After investigating individual areas, revisit the full diff once to check for missed changes, interactions, and regressions. Focus on correctness, behavior, compatibility, data integrity, security, and important missing cases.

Keep the review bounded: one systematic pass, with focused follow-up checks to confirm or reject plausible findings. No repeated broad passes or exhaustive exploration.

Report actionable issues, including credible but uncertain risks when the evidence makes them worth investigating. Do not suppress a real issue to keep the report short, and do not pad it with speculative or purely stylistic comments. For every finding, include:
- Severity, following repository conventions when available.
- Location: file and precise line or range.
- Issue: what is wrong and when it occurs.
- Cause and impact.
- A practical fix or mitigation.

Put findings first, ordered by severity. If there are no actionable findings, say so. Briefly state the reviewed base and head, any context gaps, checks actually performed, and important verification limits. Never imply that a check passed if it was not run.
