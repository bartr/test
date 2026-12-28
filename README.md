# Movies software factory template

Start with a working Go movie catalog API, sample data, tests, and
[GitHub Actions CI](.github/workflows/ci.yml). Use the
[software factory design](docs/swf.md) to add AI-assisted issue review
and implementation, with a human deciding what starts and what ships.

**This revision contains the design, not the intake or worker workflows.**
Creating an issue or applying a label does not run an agent yet. The goal
for the completed template is a first reviewed, tested, merged feature in
under an hour.

## Create New Repo

Install [GitHub CLI](https://cli.github.com/) and authenticate with `gh auth login`.

Install AW extension if necessary

```sh
gh extension install github/gh-aw  # if not already installed
```

## Create a Repo

Replace `OWNER` with your GitHub user or organization and `REPO` with a new repository name. Run from the parent directory where you want the clone:

```sh
gh repo create OWNER/REPO --template bartr/aw-movies --private --clone
cd REPO
```

## Prepare the factory

These settings are not copied from the template. You need repository admin access and a Copilot account with agent access.

### 1. Create the labels

```sh
gh label create needs-review --color FBCA04 --description "Author clarification required"
gh label create implement --color 0E8A16 --description "Maintainer authorizes implementation"
```

### 2. Configure credentials

When installing the agent workflows, use [GH-AW](https://github.github.com/gh-aw/)
and enter tokens at the secure prompts, not in a file or issue. The prototype
used these two Actions secrets on a personal repository:

| Secret | Purpose and minimum intended scope |
| --- | --- |
| `COPILOT_GITHUB_TOKEN` | Fine-grained token with **Copilot Requests** permission for model access. |
| `GH_AW_CI_TRIGGER_TOKEN` | Separate fine-grained token with **Contents: Read and write** on this repository only, for triggering CI on bot PRs. |

In Bash or Zsh, set the local environment variables:

```bash
export COPILOT_GITHUB_TOKEN=
export GH_AW_CI_TRIGGER_TOKEN=
```

In the same terminal, set the repository secrets

```sh
gh aw secrets set COPILOT_GITHUB_TOKEN --value-from-env COPILOT_GITHUB_TOKEN
gh aw secrets set GH_AW_CI_TRIGGER_TOKEN --value-from-env GH_AW_CI_TRIGGER_TOKEN
gh secret list
```

### 3. Configure workflow permissions and merge commits

Run these commands from your clone. GitHub CLI resolves `{owner}` and
`{repo}` from the current repository.

```sh
gh api --method PUT 'repos/{owner}/{repo}/actions/permissions/workflow' \
  -f default_workflow_permissions=read \
  -F can_approve_pull_request_reviews=true

# This is optional
gh api --method PATCH 'repos/{owner}/{repo}' \
  -F allow_merge_commit=true \
  -F allow_squash_merge=false \
  -F allow_rebase_merge=false \
  -F allow_auto_merge=false --silent
```

GitHub combines permission to create and approve PRs in one setting. The
worker needs it to open PRs as `github-actions[bot]`, not to approve them.
Keep write access in safe-output jobs and leave approval to a human.

Merge commits preserve the original commits and their IDs. This initial
setup leaves branch protection for later, so reviewers must check CI and
merge manually.

### 4. Verify the handoff once workflows are installed

Check that **New Issue** and **SWF worker** appear under **Actions** before
opening an issue. Start with a small documentation request that leaves
room for intake to ask clarifying questions:

```sh
gh issue create --title "Readiness check" --body "Document how a developer can tell when the local Movies API is ready."
```

Answer intake questions by editing the issue body. For example:

> Add a short "Check readiness" section to `IMPL-README.md` only. Show
> `curl -i http://127.0.0.1:8080/readyz` and explain that HTTP 200 with
> body `pass` means the catalog is loaded. No code or test changes.

Remove `needs-review`, then add `implement`. Don't also click **Assign to agent**.
Confirm the PR changes only [IMPL-README.md](IMPL-README.md).
Review the resulting PR and its test results. If GitHub asks you to approve
workflow execution, inspect the diff first; that action is separate from
approving the PR. Once `build-and-test` passes and you're satisfied with
the changes, approve the PR, select **Create a merge commit**, and confirm
the linked issue closes.

- [Original Movies experiment](EXPERIMENT-README.md) and [retrospective](RETRO.md)
- [MIT license](LICENSE)
