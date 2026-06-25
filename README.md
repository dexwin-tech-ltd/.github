# Dexwin Engineering — `.github`

This repository contains the default community health files for all repositories in the **Dexwin GitHub organization**.

## What's in here

| File | Purpose |
|------|---------|
| `PULL_REQUEST_TEMPLATE.md` | Default PR template applied to every repo in the org |

## How the PR template works

GitHub automatically uses `PULL_REQUEST_TEMPLATE.md` from this repo as the default PR description for any repository in the org that does **not** have its own template.

When a developer opens a pull request, the template pre-fills the description field — they fill it in and delete any sections that don't apply.

## Overriding the template for a specific repo

If a team needs a different template for their repository, they can add their own at:

```
<repo>/.github/PULL_REQUEST_TEMPLATE.md
```

GitHub will use the repo-level template and ignore this org-level default.

## Making changes

Changes to this repository require approval from a Dexwin GitHub org owner or admin. Open a PR with your proposed change and tag an owner to review.
