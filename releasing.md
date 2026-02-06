---
tags: [ci, release]
---

# Releasing

⚠️ To release, you **must have Admin privilege** for the [Calcite Design System](https://github.com/Esri/calcite-design-system) repository.

Releases occur on special release branches, with the following pattern: `releases/YY.R{1,3}`, where
  - YY is the last two digits of the year
  - R{1,3} is the release cycle for that year

  For example., `releases/26.R2` would be the branch for the second release in 2026.

## Monthly releases

When performing a scheduled release, first check in with Franco and/or Kitty to see if there are any pull requests that need to be merged before releasing. Once they say we are ready for release, follow the steps below. If you run into errors or other issues during the release steps, please refer to the [#troubleshooting](#troubleshooting) section for help.

### Prevent merging pull requests

When releasing during normal work hours, you should block people from merging PRs while you're releasing. To "block" PRs do the following (requires admin privilege):

1. Let the team know via Teams in the `Core - Releases` 🔒 channel (@ the channel for visibility)
1. Go to the repo settings -> "Branches"
1. Under "Branch protection rules" edit the entry for `dev`
1. Under "Require approvals" change the number from 1 to 6 and save the changes.

   ![image](https://user-images.githubusercontent.com/10986395/167955616-c796d1ff-5c1a-4332-a6d5-5288f9d20992.png)

### Release steps

When it is time to release, do the following:

1. Follow the steps in the [#prevent-merging-pull-requests](#prevent-merging-pull-requests) section.
2. Make sure all the workflows for the [most recent commit on `dev`](https://github.com/Esri/calcite-design-system/commits/dev) are completed, and `next` is deployed (if applicable).
3. Create a release branch on the latest `dev` following the conventions specified in the [#branches](#branches) section.
4. Once the release branch is pushed, it will trigger the ["Deploy Latest"](https://github.com/Esri/calcite-design-system/blob/dev/.github/workflows/deploy-latest.yml#L14) workflow, which will create a release PR using `release-please`. This PR will be titled `chore: release main` and will be tagged with `autorelease:pending`.
  - If the PR isn't created within a few minutes, you can try to kick off the workflow manually following [these steps](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/manually-running-a-workflow) or by running `gh workflow run deploy-latest.yml`.
5. Review the release PR once it is created:
  - make sure the changelog(s) and package versioning looks correct.
  - wait for a changelog-cleaning commit titled `docs: remove prerelease changelog entries` to be pushed **after** the most recent commit on the release branch 
    - this is done by the `remove-prerelease-changelog-entries.yml` action that run automatically on changes to a release branch
6. Make sure all PR checks are passing.
7. Approve and install the PR once all checks are passing. You will need to use Admin privilege to override the 6 approval rule.
8. Wait for the release's [Deploy Latest](https://github.com/Esri/calcite-design-system/actions/workflows/deploy-latest.yml) action to finish.
9. Ensure the released package(s) were deployed to NPM and that [GitHub Releases were created](https://github.com/Esri/calcite-design-system/releases).
  - You can check the NPM version(s) on the website (e.g., [calcite-components](https://www.npmjs.com/package/@esri/calcite-components?activeTab=versions)) or with the CLI:
     ```sh
     npm view @esri/calcite-components version
     ```                                                                                             
10. Once the `Deploy Latest` workflow finishes, there should be a new PR with a cherry-pick of the release commit to `dev` to with the package version and changelog section updates.
  - If the cherry-pick PR was not created successfull, you can do this manually by cherry-picking the release commit from the release branch to `dev` and create a PR. If there are merge conflicts, accept the release-branch side.
        ```sh
        git checkout -b ci/cherry-pick-release-commits origin/dev
        git cherry-pick origin/<release-branch>
        gh pr create --fill
        ```
12. Review and install the cherry-pick PR
13. Change the `dev` branch's required approvals back to 1 and save the changes (see the [#prevent-merging-pull-requests](#prevent-merging-pull-requests) section)
14. Let the team know via Teams merging is now unblocked in the initial `Core - Releases` message from earlier.

See the [#troubleshooting](#troubleshooting) section if something went wrong, or reach out to Franco for help.

### Troubleshooting

The following are some troubleshooting steps you can take if a release is unsuccessful.

1. Find the workflow run for the release [here](https://github.com/Esri/calcite-design-system/actions/workflows/deploy-latest.yml), and view the logs to find the error message.
2. Fix the error. In some cases you can resolve the issue with a temporary solution, and then fix the CI after the release is completed. For example, if there is a generated file breaks the release due to an unclean working tree, the temporary solution would be to build locally and submit a PR with the updated file. That way you won't be so time crunched when determining an actual fix to prevent the same error from occurring in the future. Reach out to Franco if a solution to the error isn't clear.
3. Once the PR with the fix is installed, make sure the new workflow run is passing.
4. **IMPORTANT:** If the new release is showing up in the [GitHub releases](https://github.com/Esri/calcite-design-system/releases) but not on NPM, you'll need to release locally. This signifies the error involved publishing to NPM, which happens after the releases and tags are created on GitHub. To release locally, run the following commands:

   ```sh
   npm install && npm run build && npm test && npm run publish:latest
   ```

If anything else comes up, please reach out to Franco for help.

## next releases

`next` releases are useful for testing incoming changes between releases. They are [released by the CI](monorepo.md#ci-for-next-releases) after 'deployable' commits are installed to `dev`. A deployable commit is:

1. a commit of type `feat` or `fix`
2. a commit that introduces a breaking change

If you need to disable `next` releases, you can do so by setting the `NEXT_RELEASE_ENABLED` GitHub Secret to anything but `true`. If you need to manually release `next`, you can run the following commands from the monorepo's root directory on the `dev` branch:

```sh
# make sure you don't have any unsaved work
git checkout dev
npm run clean
npm install
npm test
npm run version:next
# verify the changelog and package versions look correct
npm run publish:next
npm run util:push-tags
```

**IMPORTANT:** If you need to change anything after running `version:next` (e.g., a changelog entry), make sure to amend the previous commit and recreate all of the tags using the new SHA (or `HEAD`) before continuing. For example:

```sh
# manual changelog entry updates were required after versioning...
git add packages/*/CHANGELOG.md
git commit amend --no-edit
git tag -d "@esri/calcite-components@1.2.3"
git tag -d "@esri/calcite-components-react@1.2.3"
git tag -a "@esri/calcite-components@1.2.3" -m "@esri/calcite-components@1.2.3" HEAD
git tag -a "@esri/calcite-components-react@1.2.3" -m "@esri/calcite-components-react@1.2.3" HEAD
# now you can publish and push tags
```

## Patch releases

For patch releases, fixes are installed on `dev` then cherry-picked onto the corresponding release branch that is to be patched. Once a fix is pushed to a release branch, it will trigger the release workflow, which will create and update a release PR for the patch. Aside from that, the steps are the same as a [normal release](#release-steps).

The following are best practices for limiting regressions and releasing patches when necessary.

### Prior to release

- When installing big items, author(s) should:
  - Let either Kitty, Brittney, and/or Franco know of the proposed changes in advance so they can keep [key stakeholders](https://confluencewikidev.esri.com/display/Calcite/Calcite+Stakeholders) in the loop of the changes.
  - Post in the internal channel (Core - Releases 🔒) and public channel ([Announcements and Releases](https://teams.microsoft.com/l/channel/19%3aa47484dba35c4e4e859b0857f4d103db%40thread.skype/Announcements%2520and%2520Releases?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d)) to keep an eye out for issues related to the changes. This should happen after the item's PR is merged and `next` is deployed so users can start testing early.

### Scheduling

- The soonest a patch release can occur after a release should be coordinated with Kitty, Brittney, and Franco. A timeline and coordination helps to ensure stability, while also allowing enough time for users to find any other regressions so that we don't need to release multiple patch releases.
- Once we decide a patch release is needed, notify the public channel ([Calcite Components](https://teams.microsoft.com/l/channel/19%3afd15b51dacd24e70895ec1218a54ae06%40thread.skype/Calcite%2520Components?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d)) about the known issues and plans for an incoming patch release.
- Check-in daily with the team in the internal release channel about known issues, reported regressions, and fix statuses.
- Remind the team two days before and the day of the scheduled patch release to make sure everything is included.
