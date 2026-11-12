---
tags: [dev, pull request, pr, review, conventions]
---

This document provides a set of guidelines for authoring and reviewing pull requests (PRs) in the Calcite Design System. Adhering to the guidelines improves the consistency and quality of our code and ensures we are all on the same page.

# Authoring PRs

## New PR Checklist

When opening a new PR, follow the below checklist:

1. Open the PR as a **draft**, allowing iteration and refinement before formal team review
	1. Draft PRs should not be reviewed unless explicitly requested. This helps avoid spending time on code that is still evolving.
2. Ensure the PR title adheres to the conventional commit format
3. Ensure the PR description clearly explains the changes made (intent), scope, test coverage, and any known limitations.
	1. If the PR includes a deprecation, refer to the [deprecation](#deprecation-prs) section
4. If there are visual changes, add the `pr ready for visual snapshots` label. If not, add the `skip visual snapshots` label.
	1. See the [visual changes](#visual-changes-snapshots) section for more information about re-running or skipping snapshots
5. Request an initial review from GitHub Copilot to catch any errors or improvement opportunities
	1. **Important**: Use your best judgment when reviewing Copilot comments. Some suggestions may not align with our tech stack, best practices, or conventions. Respond to irrelevant comments with context and mark them as resolved.
	2. **Ensure** all Copilot review comments are resolved before moving on, unless they require input from other team members. Comments that are not relevant or within scope can be resolved with a
6. Perform a self-review of the PR, adding comments to areas where extra context may be helpful or special attention is required
7. Address relevant CI check failures
	1. If checks are failing unexpectedly, reach out in the [Core - Development Teams channel](https://teams.microsoft.com/l/channel/19%3A4f39d2df65734cf4a4a1843eea9aa040%40thread.skype/Core%20-%20Development?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d&ngc=true) with the check link/error and cc [@jcfranco](https://github.com/jcfranco)
8. Mark the PR as ready for review, and [request reviewers](#requesting-reviewers) based on the PR's scope
	1. Use the PR body or comments to callout areas that need review from a specific individual or group

## Requesting Reviewers

For general development reviews, request a review from the below **in order**:

1. Specific team member/s that recently worked on the affected files based on GitHub suggestions, Git Blame, your knowledge, or the [Areas of Focus page](https://confluencewikidev.esri.com/display/Calcite/Areas+of+focus).
2. The [`Esri/calcite-devs`](https://github.com/orgs/Esri/teams/calcite-devs) group when a specific reviewer is not applicable or extra eyes are needed. This notifies all the devs, so be wary of over using it.

**If visual changes have been made:** request a review from the related designer or the [`Esri/calcite-designers`](https://github.com/orgs/Esri/teams/calcite-designers) group to review screenshot diffs, and optionally mention them to increase visibility (especially for design-driven updates).

**If JSDoc/documentation changes have been made:** request a review from the [`Esri/calcite-pes`](https://github.com/orgs/Esri/teams/calcite-pes) group to ensure documentation style and tone consistency.

## Visual Changes / Snapshots

PRs that may affect visual behavior must have screenshot tests run and approved, via the `pr ready for visual snapshots` label.

A member of the [`Esri/calcite-designers`](https://github.com/orgs/Esri/teams/calcite-designers) group must review and approve new or updated screenshot diffs. Obvious false positives can be accepted prior to design review.

When visual snapshots have already been approved, but additional changes were made:

- If the changes may affect visual behavior: remove and add the label to run the snapshots again, and ping an involved designer or the [`Esri/calcite-designers`](https://github.com/orgs/Esri/teams/calcite-designers) group.
- If the changes do not affect visual behavior (or are not expected to via rebasing branch etc.): leave the label on but add `skip visual snapshots` in addition, along with a comment that the recent changes should not affect visual behavior.

## Scope context
## Deprecation PRs

When a pull request is strictly intended to deprecate an existing feature or component, use the `deprecate` commit type. This type is reserved for noting changes under the "Deprecations" section of the changelog.

If deprecations are part of a broader change, such as introducing a new `feat` or making a `fix`, a `deprecate` entry can be added to the bottom of the PR body following the format described in the [release-please documentation](https://github.com/googleapis/release-please#what-if-my-pr-contains-multiple-fixes-or-features).

### Example of adding a deprecation entry on a feature PR

```text
PR title:

feat(avatar): add in an awesome new feature ✨

Description:

This PR adds in feature x which will make everything work flawlessly forever.

deprecate(avatar): deprecate old unnecessary property 🗑️
```

⚠️ Only add the `deprecate` entry at the bottom of the PR body, as shown above, when the PR is not already scoped as a deprecation.

### Deprecation context

Ensure the PR title and/or description clearly states **what** is being deprecated, **why** it is being deprecated (or make sure the linked issue states it), and the **migration plan**. This helps provide better context to users and tracks internal decisions for future reference.

## Follow-up issues

If a finding during the PR process requires a follow-up issue:

- Tag the [`Esri/calcite-pes`](https://github.com/orgs/Esri/teams/calcite-pes) group in a comment so a related issue can be created, estimated, and prioritized for an upcoming milestone
- Provide context and details for the new issue/s to better prepare for the follow-up work
## Automated dependency update PRs

These PRs are typically straightforward and only require approval before merging.

If a check is failing:

- If it's something impacted by your changes, please address the failure in order to help the PR move along
- If it's something complicated, needs more time or is related to test instability, comment on the PR about any findings and bring this up in the [Core - Development Teams channel](https://teams.microsoft.com/l/channel/19%3A4f39d2df65734cf4a4a1843eea9aa040%40thread.skype/Core%20-%20Development?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d&ngc=true), where we will either
	- Provide assistance, or
	- Get confirmation to create a follow-up issue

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
- PR title adheres to conventional commits
- Ensure all files are relevant to the associated issue
- Ask clarifying questions about changes if you don't understand something. This ensures knowledge sharing and helps identify information that might be useful to add as comments or rename variables/functions.
### Comments

When commenting, it is crucial to provide the (PR) author with the priority/context of each comment, e.g., what must be changed, what's a nice-to-have, etc.

Use the following syntax to shed light on the type of comment:

- `Nit`: minor adjustments that shouldn't prevent merging
- `Suggestion`: alternative approach that shouldn't prevent merging
- `Sidenote`: a relevant note that is not critical to the reviewed PR (should either stem a discussion or an issue/PR to follow-up)
- `Typo`: address typographical errors (these should be fixed before merging)

Be as specific as possible in your comments to offer reasoning and avoid misinterpretation.

If there is a lot of back-and-forth between the reviewer and author, reach out via chat or schedule a call to make sure everyone is on the same page. Once everything is resolved, make sure to summarize the discussion points and resolution in the PR before moving forward.

### Submitting

**Be accurate** in your review submission. This helps the author confidently know when to merge the PR.
- `Request changes` if the PR requires a second pass from you after updates or if the PR should not be merged in its current state.
- `Approve` the PR if it can be merged in its current state.

If the PR only requires a couple straightforward changes, you can approve the PR and communicate that it is good to merge once those changes are resolved.

Getting extra pairs of eyes on reviews is always a good idea, but not necessary. If you'd like to get someone else to take a look, please mention them or add them as reviewers. Similarly, if you are unfamiliar with the changes, please call this out to give a better idea on whether additional reviewers may be needed. If you're unsure on who to contact, refer to the [requesting reviewers](#requesting-reviewers) section.
