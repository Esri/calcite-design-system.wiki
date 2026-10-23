---
tags: [ci, release]
---

⚠️ To release, you **must have administrative privileges 🔐** for the [Calcite Design System](https://github.com/Esri/calcite-design-system) repository.

## GitHub CLI

Examples using `gh` require the [GitHub CLI](https://cli.github.com/), a command-line tool for working with GitHub repositories, pull requests, and Actions workflows. Install it and authenticate to `github.com` with `gh auth login`; check the active account with `gh auth status`.

CLI authentication does not grant repository permissions: release actions still require the privileges noted above. Run examples from a Calcite checkout, or specify `--repo Esri/calcite-design-system` so they target the correct repository. Workflow-dispatch examples also need `--ref <release-branch>` to run on the intended branch. The linked GitHub web-interface instructions remain an alternative to the CLI.

## Branches

Releases occur on special release branches that follow the pattern `releases/YY.R<cycle>`, where:

- `YY` is the last two digits of the year
- `<cycle>` is the numeric release cycle for the year, such as `1`, `2`, or `3`

For example, `releases/26.R2` is the branch for the second release in 2026.

## Confirm Release

Before a scheduled release, check in with Franco and/or Kitty to confirm that we are ready to release 🚀 **and** to determine whether any pull requests need to be merged before the release process begins. Once they confirm readiness, follow the steps below. If you encounter errors or issues, refer to the [troubleshooting](#troubleshooting) section for help.

### Prevent merging pull requests

During a release, block pull request merges to prevent new commits from being added to the codebase or creating merge conflicts. To prevent pull requests from merging (requires administrative privileges 🔐):

1. Notify Calcite team members via Teams in the `Core - Releases` 🔒 channel (use `@Core - Releases` for visibility 👀).
2. Go to the repository settings and select **Branches**.
3. Under "Branch protection rules," edit the entry for `dev`.
4. Under "Require approvals," change the number from 1 to 6 and save.

   ![image](https://user-images.githubusercontent.com/10986395/167955616-c796d1ff-5c1a-4332-a6d5-5288f9d20992.png)

### Reverting changes before a release

During final verification for a release milestone, a major issue or bug may be discovered in a change that is otherwise ready to ship. If the issue is likely to be obvious to users, do not leave the broken change in the release with the expectation that it will be fixed in a patch release. Coordinate with Franco and/or Kitty to decide whether the change must be reverted before release.

When a change is selected for a revert:

1. Communicate the decision in a team visible release discussion. Include links to the issue and revert pull request, explain what is being reverted and why, and identify any related work that should pause or be reverted (for example, corresponding Figma changes).
2. Create new comments on the issue with the revert decision and status updates of the revert and tag the PEs and Design for visibility.
3. Open a pull request to revert the change.
4. Update the description of the **original pull request being reverted** with a [Release Please commit override](https://github.com/googleapis/release-please#how-can-i-fix-release-notes) so the original change is not included in the changelog. Add this block to the PR description, using a `chore:` commit message so it's not included in the changelog:
   ```text
   BEGIN_COMMIT_OVERRIDE
   chore: <brief description of the reverted change>
   END_COMMIT_OVERRIDE
   ```
5. During release readiness checks, make sure to check for `revert` commits and trace each one to its original pull request. Confirm that the revert is included in the release branch and that the released code and changelog reflect the intended outcome.

### Release steps

When it is time to release:

1. Follow the steps in [#prevent-merging-pull-requests](#prevent-merging-pull-requests).
2. Ensure all workflows for the [most recent commit on `dev`](https://github.com/Esri/calcite-design-system/commits/dev) are complete and that `next` is deployed, if applicable.
3. Create a release branch from the latest `dev`, following the conventions in [#branches](#branches).
4. Once the release branch is pushed, it triggers the ["Deploy Latest"](https://github.com/Esri/calcite-design-system/blob/dev/.github/workflows/deploy-latest.yaml) workflow, which creates a release PR using `release-please`. The PR title includes the release branch and is tagged `autorelease: pending`.
   - If the PR isn't created within a few minutes, trigger the workflow manually on the **release branch**, following [these steps](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/manually-running-a-workflow) or by running `gh workflow run deploy-latest.yaml --repo Esri/calcite-design-system --ref <release-branch>`.
5. Review the release PR:
   - Ensure the changelog(s) and package versioning look correct.
   - Wait for a changelog-cleaning commit titled `docs: remove prerelease changelog entries` to be pushed **after** the most recent commit on the release branch. This is done by the `remove-prerelease-changelog-entries.yml` action, which runs automatically on changes to a release branch.
   - If the changelog needs to be manually updated, add a commit to the `release-please` PR **as well** as in the PR body (used for the GitHub release).
6. Make sure all PR checks pass.
7. Approve and merge the PR once all checks pass. You will need administrative privileges 🔐 to override the 6-approval rule.
8. Wait for the release's [Deploy Latest](https://github.com/Esri/calcite-design-system/actions/workflows/deploy-latest.yaml) action to finish.
9. Ensure the released package(s) were deployed to NPM and that [GitHub Releases were created](https://github.com/Esri/calcite-design-system/releases).
   - _Note_ sometimes the NPM site is cached, you can confirm via an incognito browser.
   - You can check the NPM version(s) on the website (e.g., [calcite-components](https://www.npmjs.com/package/@esri/calcite-components?activeTab=versions)) or with the CLI:
     ```sh
     npm view @esri/calcite-components version
     ```
10. Once the `Deploy Latest` workflow finishes, a new PR should be created to cherry-pick 🍒 the release commit to `dev` and update the package version and changelog section.

    - If the cherry-pick PR 🍒 was not created successfully, inspect the workflow logs before retrying. From a clean working tree, fetch the latest branches and cherry-pick the actual release commit onto a new branch based on `origin/dev`:
      ```sh
      git fetch origin
      git checkout -b ci/cherry-pick-release-commit origin/dev
      git cherry-pick <release-commit-sha>
      ```
    - Resolve changelogs using the release commit. For package versions and `pnpm-lock.yaml`, retain `dev` when its Components version is newer than the release; otherwise use the release version. Do not blindly accept the release side for every conflict. This matches the [workflow's conflict handling](https://github.com/Esri/calcite-design-system/blob/dev/.github/workflows/deploy-latest.yaml).
    - Finish the cherry-pick if conflicts occurred, then push the branch and open a PR targeting `dev`:
      ```sh
      git push -u origin HEAD
      gh pr create --fill --base dev --label "skip visual snapshots"
      ```

11. Review and merge the cherry-pick PR.
12. Change the `dev` branch's required approvals back to 1 and save (see [#prevent-merging-pull-requests](#prevent-merging-pull-requests)).
13. Notify the team via the initial Teams thread in the `Core - Releases` channel created earlier that merging is now unblocked.

Refer to the [#troubleshooting](#troubleshooting) section if something went wrong, or reach out to Franco for assistance and Kitty for coordination and communications.

### Troubleshooting

If a release is unsuccessful, try the following steps:

1. Find the workflow run for the release in the [`deploy-latest.yaml` action](https://github.com/Esri/calcite-design-system/actions/workflows/deploy-latest.yaml), and view the logs to find the error message.
2. Fix the error. In some cases, you can resolve the issue with a temporary solution and fix the CI after the release is complete. For example, if a generated file prevents the release because it leaves the working tree unclean, build locally and submit a PR with the updated file. This avoids the time pressure of determining a permanent fix during the release. Reach out to Franco if the solution is unclear.
3. Once the PR with the fix is merged, make sure the new workflow run passes.
4. **IMPORTANT:** If the new release appears in [GitHub releases](https://github.com/Esri/calcite-design-system/releases) but not on npm, inspect the logs and confirm which packages failed to publish. GitHub releases and tags are created before npm publishing. If local publishing is required, check out the exact release commit on its release branch, use a clean working tree and the configured Node/pnpm versions, and authenticate to npm with publishing privileges. Then run:

   ```sh
   pnpm install --frozen-lockfile && pnpm build && pnpm test && pnpm publish:latest
   ```

Verify all package versions and dist-tags after recovery, and complete any remaining release-asset upload or cherry-pick steps from the failed workflow. If anything else comes up, reach out to Franco for help.

## next releases

`next` releases are useful for testing incoming changes between releases. They are [released by the CI](monorepo.md#ci-for-next-releases) after 'deployable' commits are merged to `dev`. A deployable commit is:

1. A commit of type `feat` or `fix`
2. A commit that introduces a breaking change

To disable `next` releases, set the `NEXT_RELEASE_ENABLED` GitHub secret to anything other than `true`. To release `next` manually, run the following commands from the monorepo's root directory on the `dev` branch:

```sh
# Start with a clean working tree; clean also removes untracked files.
git checkout dev
git pull --ff-only
pnpm clean
pnpm install --frozen-lockfile
pnpm version:next
# Verify that the changelog and package versions look correct.
pnpm build
pnpm test
pnpm publish:next
pnpm util:push-tags
```

**IMPORTANT:** If you need to change anything after running `version:next` (e.g., a changelog entry), amend the previous commit and recreate all tags using the new SHA (or `HEAD`) before continuing. For example:

```sh
# Manual changelog entry updates were required after versioning.
git add packages/*/CHANGELOG.md
git commit --amend --no-edit
git tag -d "@esri/calcite-components@1.2.3"
git tag -d "@esri/calcite-components-react@1.2.3"
git tag -a "@esri/calcite-components@1.2.3" -m "@esri/calcite-components@1.2.3" HEAD
git tag -a "@esri/calcite-components-react@1.2.3" -m "@esri/calcite-components-react@1.2.3" HEAD
# Now you can publish and push tags.
```

## Patch releases

For patch releases, fixes are merged into `dev` and then cherry-picked 🍒 onto the corresponding release branch for the patch. Once a fix is pushed to a release branch, it triggers the release workflow, which creates or updates a release PR for the patch. Otherwise, the steps are the same as for a [normal release](#release-steps).

Best practices for limiting regressions and releasing patches when necessary:

### Prior to release

- When merging large changes, authors should:
  - Notify Kitty and/or Franco of the proposed changes in advance so they can keep [key stakeholders](https://confluencewikidev.esri.com/display/Calcite/Calcite+Stakeholders) in the loop.
  - Post in the internal channel (Core - Releases 🔒) and public channel ([Announcements and Releases](https://teams.microsoft.com/l/channel/19%3aa47484dba35c4e4e859b0857f4d103db%40thread.skype/Announcements%2520and%2520Releases?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d)) to watch for issues related to the changes. This should happen after the item's PR is merged and `next` is deployed so users can start testing early.

### Scheduling

- The soonest a patch release can occur after a release should be coordinated with Kitty and Franco. A timeline and coordination help ensure stability, while allowing time for users to find other regressions so multiple patch releases aren't needed.
- Once a patch release is needed, notify the public channel ([Calcite Components](https://teams.microsoft.com/l/channel/19%3afd15b51dacd24e70895ec1218a54ae06%40thread.skype/Calcite%2520Components?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d)) about the known issues and plans for an incoming patch release.
- Check in daily with the team in the internal release channel about known issues, reported regressions, and fix statuses.
- Remind the team two days before and the day of the scheduled patch release to make sure everything is included.
