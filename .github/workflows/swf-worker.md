---
on:
  issues:
    types: [labeled]

if: github.event.label.name == 'implement' && !contains(github.event.issue.labels.*.name, 'needs-review')

permissions:
  actions: read
  contents: read
  issues: read
  pull-requests: read

engine: copilot

tools:
  github:
    toolsets: [default]

network: defaults

pre-steps:
  - name: Verify worker authorization and duplicate-work guards
    env:
      GH_TOKEN: ${{ github.token }}
      ISSUE_NUMBER: ${{ github.event.issue.number }}
      WORKFLOW_NAME: swf-worker
    run: |
      set -euo pipefail

      labels=$(gh api "repos/${GITHUB_REPOSITORY}/issues/${ISSUE_NUMBER}" --jq '.labels[].name')
      if ! grep -Fxq implement <<<"$labels"; then
        echo "Blocked: implement label is absent"
        exit 1
      fi
      if grep -Fxq needs-review <<<"$labels"; then
        echo "Blocked: needs-review is still present"
        exit 1
      fi

      open_pr_count=$(gh pr list \
        --repo "${GITHUB_REPOSITORY}" \
        --state open \
        --search "Closes #${ISSUE_NUMBER} in:body" \
        --json number \
        --jq 'length')
      if [ "$open_pr_count" -ne 0 ]; then
        echo "Blocked: an open pull request already references issue #${ISSUE_NUMBER}"
        exit 1
      fi

      active_run_count=$(gh run list \
        --repo "${GITHUB_REPOSITORY}" \
        --workflow "${WORKFLOW_NAME}.lock.yml" \
        --status in_progress \
        --json databaseId \
        --jq 'length')
      if [ "$active_run_count" -gt 1 ]; then
        echo "Blocked: another SWF worker run is active"
        exit 1
      fi

safe-outputs:
  add-comment:
  create-pull-request:
  update-issue:
---

# SWF worker

Implement the triggering issue only under the authorization and duplicate-work
guards above. Read the current issue body, not comments or earlier issue bodies.
Never push to `main`.

1. Confirm the issue is open, the `implement` label is present, and
   `needs-review` is absent.
2. Create a branch for the implementation.
3. Implement the issue, update tests and documentation, and run the build and
   test commands already used by this repository.
4. Open a pull request against `main` with test results and a closing reference
   containing `Closes #<issue-number>`.
