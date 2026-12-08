---
tags: [dev, pull request, pr, review, conventions]
---

This document outlines Calcite's guidelines for authoring and reviewing pull requests (PRs). Adhering to the guidelines improves the consistency and quality of our code and ensures we are all on the same page.

# Authoring PRs

## New PR Checklist

When opening a new PR, follow these steps:
1. Open the PR as a **draft**, allowing iteration and refinement before formal team review.
  1. Draft PRs should not be reviewed unless explicitly requested. This helps avoid spending time on code that is still evolving.
2. Ensure the PR title adheres to the [conventional commit format](https://github.com/Esri/calcite-design-system/blob/dev/CONTRIBUTING.md#commit-message-format)
3. Ensure the PR description clearly explains the changes made (intent), scope, test coverage, and any known limitations.
  1. If the PR includes a deprecation, refer to the [deprecation](#deprecation-prs) section.
4. If there are visual changes or additions, add the `pr ready for visual snapshots` label. If not, add the `skip visual snapshots` label.
  1. See the [visual changes](#visual-changes-snapshots) section for more information about re-running or skipping snapshots.
5. Request an initial review from GitHub Copilot to catch any errors or improvement opportunities.
  1. **Ensure** all Copilot review comments are resolved before moving on, using your best judgement. Some suggestions may not align with our tech stack, best practices, or conventions. **Resolve the comments** using the [built-in resolution options](https://github.blog/changelog/2026-08-27-copilot-code-review-resolution-reasons-and-expanded-capabilities/), and add a comment with the relevant context.
6. Perform a self-review of the PR, adding comments to areas where extra context may be helpful or special attention is required.
7. Address relevant CI check failures.
  1. If checks are failing unexpectedly, reach out in the [Core - Development Teams channel](https://teams.microsoft.com/l/channel/19%3A4f39d2df65734cf4a4a1843eea9aa040%40thread.skype/Core%20-%20Development?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d&ngc=true) with the check link/error and cc [@jcfranco](https://github.com/jcfranco)
8. Mark the PR as ready for review, and request reviewers based on the PR's scope.
8. Mark the PR as ready for review, and [request reviewers](#requesting-reviewers) based on the PR's scope
  1. Use the PR body or comments to call out areas that need review from a specific individual or group.

## Requesting Reviewers

Request reviews for a PR in the following order:

1. Specific team members that recently worked on the affected files based on GitHub suggestions, Git Blame, or your knowledge of team members area of focus.
  1. If a specific reviewer is not applicable or extra eyes are needed, use the [`Esri/calcite-devs`](https://github.com/orgs/Esri/teams/calcite-devs) group. **This group notifies all Calcite developers, so be wary of overusing it**.
2. **If UI or UX changes have been made**, request a review from the related designer or the [`Esri/calcite-designers`](https://github.com/orgs/Esri/teams/calcite-designers) group to review screenshot diffs and optionally mention them to increase visibility (especially for design-driven updates).
3. **If JSDoc/documentation changes have been made**, request a review from the [`Esri/calcite-pes`](https://github.com/orgs/Esri/teams/calcite-pes) group to ensure documentation style and tone consistency.

## Visual Changes / Snapshots

If the PR's linked issue contains the `visual changes` label or the PR contains [visual changes](#visual-changes-definition), Chromatic screenshot tests must be run and approved by adding the `pr ready for visual snapshots` label to the PR. Removing and re-adding the label is required to re-run snapshots, e.g. when pushing additional updates. or syncing the branch with `dev`.

A member of the [`Esri/calcite-designers`](https://github.com/orgs/Esri/teams/calcite-designers) group must review and approve new or updated screenshot diffs. Unrelated false positives can be accepted or denied by PR authors prior to design review.

If visual snapshots are not necessary for the PR (e.g. changes to documentation, CI, Storybook, etc.), add the `skip visual snapshots` label instead.

When visual snapshots have already been approved, but additional changes were made:

- If the changes may affect visual behavior: remove the `pr ready for visual snapshots` label, then re-add it to trigger a new run of the snapshot tests and ping an involved designer or the [`Esri/calcite-designers`](https://github.com/orgs/Esri/teams/calcite-designers) group.
- If the changes do not affect visual behavior (or are not expected to via rebasing the branch, etc.): leave the `pr ready for visual snapshots` label on but add `skip visual snapshots` in addition, along with a comment that the recent changes should not affect visual behavior.

### Visual changes definition

Visual changes include issues and/or PR's that introduce a visual alteration that is not backwards compatible. If the change could prevent a visual test from passing, the change should be considered a visual change. Visual changes should be coordinated with designers and have consistency across the design system in mind.

Visual changes can be a standalone change or be introduced with breaking changes. For instance, [Split button consistent divider across appearances](https://github.com/Esri/calcite-design-system/issues/8142) and [List scales, padding, spacing, and font sizes](https://github.com/Esri/calcite-design-system/issues/7100).

## Deprecation PRs


When a pull request is strictly intended to deprecate an existing feature or component, use the `deprecate` commit type. This type is reserved for noting changes under the "Deprecations" section of the changelog.

If deprecations are part of a broader change, such as introducing a new `feat` or making a `fix`, a `deprecate` entry can be added to the bottom of the PR body following the format described in the [release-please documentation](https://github.com/googleapis/release-please#what-if-my-pr-contains-multiple-fixes-or-features).

### Example of adding a deprecation entry on a feature PR

```text
PR title:

feat(avatar): add in an awesome new feature ✨

Description:

This PR adds in feature x which will make everything work flawlessly forever.

The new feature replaces the old property, making it no longer needed.

deprecate(avatar): deprecate the old property, use the new feature instead 🗑️
```

⚠️ Only add the `deprecate` entry at the bottom of the PR body, as shown above, when the PR is not already scoped as a deprecation.

### Deprecation context


Ensure the PR title and/or description clearly states **what** is being deprecated, **why** it is being deprecated (or make sure the linked issue states it), and a **migration plan** when applicable. This helps provide better context to users and tracks internal decisions for future reference.

Read the [Deprecation Guidance wiki](https://github.com/Esri/calcite-design-system/wiki/Deprecation-Guidance) for more details.

## Follow-up issues

If a finding during the PR process requires a follow-up issue:

- Tag the [`Esri/calcite-pes`](https://github.com/orgs/Esri/teams/calcite-pes) group in a comment so a related issue can be created, estimated, and prioritized for an upcoming milestone
- Provide context and details for the new issue/s to better prepare for the follow-up work

## Automated dependency update PRs

The Renovate bot handles automated dependency updates, tracking them in the [Dependency Dashboard](https://github.com/Esri/calcite-design-system/issues/7474). These PRs are typically straightforward and only require approval before merging.

Some dependencies need to be coordinated with our releases or other dependencies (e.g., a major bump to a dependency might need to wait for a breaking change release depending on how it's used), so please reach out in the [Core - Development Teams channel](https://teams.microsoft.com/l/channel/19%3A4f39d2df65734cf4a4a1843eea9aa040%40thread.skype/Core%20-%20Development?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d&ngc=true) if you are unfamiliar with the process.

If a check is failing:

- If it's something impacted by your changes, please address the failure in order to help the PR move along
- If it's something complicated, needs more time or is related to test instability, comment on the PR about any findings and bring this up in the [Core - Development Teams channel](https://teams.microsoft.com/l/channel/19%3A4f39d2df65734cf4a4a1843eea9aa040%40thread.skype/Core%20-%20Development?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d&ngc=true), where we will either
	- Provide assistance, or
	- Get confirmation to create a follow-up issue

## Auto-merging

[GitHub's auto-merge](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/automatically-merging-a-pull-request) can be **manually enabled** per PR, allowing it to be merged automatically once all checks and approvals have passed. This can be useful in varying scenarios, for example:

1. Once a PR is approved, but tests are still running – you can opt-in to let auto-merge handle the install and skip having to check the PR again in ~10 mins (assuming everything is ✅).
2. Dependency bumping PRs - since each PR updates the `package-lock.json`, installing one causes others to rebase (managed by Renovate) and rerun test suites again. When this happens, enabling auto-merge would take care of the install once everything is settled.
3. A sync with `dev` after a PR is approved/passing – if a PR has been approved, but needed to be synced with `dev` before merging, enabling auto-merge after applying the needed screenshot label will avoid coming back to install once checks pass, similar to #1.
4. Manually stacked PRs – if **not** using `gh-stack`, this helps with installs once the PR layers above the base are rebased and approved.

# Reviewing PRs

Review PRs when requested in a thorough and timely manner, and ensure to accurately [submit](#submitting) your review.

If you are not able to confidently review or approve the entire scope of a PR, call it out in the submission comment along with what sections were reviewed.

The team relies on GitHub notifications/emails to ensure you are aware of review requests and group mentions. If you are not receiving notifications, adjust your GitHub notification settings and reach out in the [Core - General Teams channel](https://teams.microsoft.com/l/channel/19%3Ae82c6c80246d4e9f8eb7339e4d677b60%40thread.skype/Core%20-%20General?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d&ngc=true) if assistance is needed.

## Considerations

Focus on the following items while reviewing:

- Consistency (naming, patterns, etc.) 📚
- Adhering to guidelines 🤝📚
- Improvements or alternatives to a solution, if applicable
- Typos and grammar
- PR title adheres to [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)
- Ensure all changes are relevant to the associated issue
- Ask clarifying questions about changes if you don't understand something. This ensures knowledge sharing and helps identify information that might be useful to add as comments or rename variables/functions.

## Comments

When commenting, it is crucial to provide the (PR) author with the priority/context of each comment, e.g., what must be changed, what's a nice-to-have, etc.

Comments should follow the [Conventional Commit Labels](https://conventionalcomments.org/#labels) format, with the most common being `Nit`, `Suggestion`, `Sidenote`, and `Typo`.

Be as specific as possible in your comments to offer reasoning and avoid misinterpretation. When a `Sidenote` or follow-up requires action, be sure to specify who will take the action, e.g., "Sidenote: we should…" vs. "Sidenote: could you…" or "Sidenote: I’ll create a follow-up issue…").

If there is a lot of back-and-forth between the reviewer and author, reach out via chat or schedule a call to make sure everyone is on the same page. If a decision can’t be reached, bring in the dev, design, and/or PE leads to help reach a resolution. Once everything is resolved, make sure to summarize the discussion points and resolution in the PR before moving forward.

## Submitting

**Be accurate** in your review submission. This helps the author confidently know when to merge the PR.

- `Request changes` if the PR requires a second pass from you after updates or if the PR should not be merged in its current state.
- `Approve` the PR if it can be merged in its current state.
  - If the PR only requires a couple straightforward changes, you can approve it and communicate that the PR can be merged once those changes are resolved through trivial and direct changes.

Getting extra pairs of eyes on reviews is always a good idea, but not necessary. If you'd like to get someone else to take a look, please mention them or add them as reviewers. Similarly, if you are unfamiliar with the changes, please call this out to give a better idea on whether additional reviewers may be needed. If you're unsure on who to contact, refer to the [requesting reviewers](#requesting-reviewers) section.
