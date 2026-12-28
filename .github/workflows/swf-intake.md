---
on:
  issues:
    types: [opened]

permissions:
  contents: read
  issues: read
  pull-requests: read

engine: copilot

tools:
  github:
    toolsets: [default]

network: defaults

safe-outputs:
  add-comment:
  add-labels:
    allowed: [needs-review]
  remove-labels:
    allowed: [needs-review]
---

# New Issue

Review the triggering issue for implementation readiness. Read the issue body
as the source of truth, not comments or earlier issue bodies.

1. Confirm the goal is specific, the scope is bounded, the expected behavior is
   observable, and acceptance criteria are testable.
2. If clarification is needed, post one concise comment containing:
   - the missing information,
   - suggested answers,
   - a rewritten or proposed issue body that resolves each gap.
   Add `needs-review` and do not add `implement`.
3. If the request is already clear, do not comment or add labels. Wait for a
   maintainer to authorize implementation separately.
4. Never start implementation, create a branch or pull request, or interpret
   removal of `needs-review` as authorization.
