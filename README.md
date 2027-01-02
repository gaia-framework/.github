# GAIA organization workflows

## Sync a release back to development

Call `.github/workflows/sync-release.yml` from your release workflow after the stable release job succeeds. It opens a pull request in the calling repository. Merging that PR with a merge commit brings the release tag into the development branch's history.

```yaml
  sync:
    needs: publish
    permissions:
      contents: write
      pull-requests: write
    uses: gaia-framework/.github/.github/workflows/sync-release.yml@<reviewed-commit-sha>
```

On a closed pull request, the workflow accepts a merged `release/*` or `hotfix/*` branch from the same repository into its default branch. The job skips fork repositories and PRs from forks. On a manual release workflow, pass `release-tag` from the successful publication job. The workflow resolves the published tag to its commit and checks that the source branch contains it. Drafts and prereleases are ineligible.

| Input | Default | Purpose |
| --- | --- | --- |
| `source-branch` | Caller's default branch | Branch receiving releases, including `main` or `master`. |
| `target-branch` | `develop` | Existing branch to synchronize. |
| `release-tag` | Empty | Published stable tag, required for a manual dispatch. |
| `auto-merge` | `true` | Request merge-commit auto-merge when the repository enables it. Set to `false` for a maintainer to merge. |

Enable **Allow GitHub Actions to create and approve pull requests** and allow merge commits in adopting repos. The workflow uses the caller's built-in token and never approves its own PR. Approve the PR's workflow runs if GitHub prompts, then follow the target branch's check and review requirements. For conflicts, merge the target into the sync branch, resolve the conflicts there, and merge the PR with a merge commit. Reruns reuse the PR and skip a revision already present on the target.

Copyright (c) 2026-2027 GAIA Framework contributors
