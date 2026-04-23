---
tags: [dev, pull request, pr, review, conventions]
---

# PR Review Guidelines

This document aims to provide a set of guidelines to encourage developers to submit more pull request (PR) reviews. Adhering to the guidelines will improve the consistency and quality of our code and make sure we are all on the same page.

### Types of PR reviews and suggested workflows

#### Automated dependency updates

These are typically straightforward and only require approval before merging.

- When a check is failing:
  - If it's something impacted by your changes, please address the failure in order to help the PR move along
  - If it's something complicated, needs more time or is related to test instability, comment on the PR about any findings and bring this up in the core channel, where we will either
    - Provide assistance, or
    - Get confirmation to create a follow-up issue

#### Documentation updates

- Review and approve if everything looks good from an editorial perspective
- assign the [`Esri/calcite-pes`](https://github.com/orgs/Esri/teams/calcite-pes) group to review and ensure doc tone consistency

#### If there are visual changes associated with a PR

- Make sure to apply the `pr ready for screenshot tests` label
  - If there are additional visual changes since the last screenshot test run, this label will need to be removed then added again to schedule another test run
- Assign the [`Esri/calcite-designers`](https://github.com/orgs/Esri/teams/calcite-designers) group to review screenshot diffs, and optionally mention them to increase visibility (especially for design-driven updates)
- Wait for design review prior to accepting new or updated screenshot diffs. Obvious false positives can be accepted prior to design review.

#### If a follow-up issue is needed during the PR review

- Tag the [`Esri/calcite-pes`](https://github.com/orgs/Esri/teams/calcite-pes) group in a comment so a related issue can be created, estimated, and prioritized for an upcoming milestone
- Provide context and details for the new issue(s) to better we prepare ourselves for future follow-up work

#### If PR checks are failing unexpectedly

- Reach out in the [Core - General Teams channel](https://teams.microsoft.com/l/channel/19%3Ae82c6c80246d4e9f8eb7339e4d677b60%40thread.skype/Core%20-%20General?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d&ngc=true) about this and cc [@jcfranco](https://github.com/jcfranco).

### Deprecation PRs

When a pull request is strictly intended to deprecate an existing feature or component, use the `deprecate` commit type. This type is reserved for noting changes under the "Deprecations" section of the changelog.

If deprecations are part of a broader change, such as introducing a new `feat` or making a `fix`, a `deprecate` entry can be added to the bottom of the PR body following the format described in the [release-please documentation](https://github.com/googleapis/release-please#what-if-my-pr-contains-multiple-fixes-or-features).

#### Example of adding deprecation entry on a feature PR

```text
PR title:

feat(avatar): add in an awesome new feature ✨

Description:

This PR adds in feature x which will make everything work flawlessly forever.

deprecate(avatar): deprecate old unnecessary property 🗑️
```

⚠️ Make sure to add the `deprecate` entry at the bottom of the PR body as shown above only when the PR is not already scoped as a deprecation.

### Reviewing

- In addition to requesting a review on GitHub, the quickest way to get attention for your PR is to post a message in the [Core - Development Teams channel](https://teams.microsoft.com/l/channel/19%3A4f39d2df65734cf4a4a1843eea9aa040%40thread.skype/Core%20-%20Development?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d&ngc=true).
- Before starting a review on a **_non-draft_** PR (see [**Draft PRs**](#draft-prs) below), use the 👀 reaction to let others know the PR is being reviewed.
- If the review was requested via a Teams message, use one of the following reactions to indicate status:
  - ⁠👀 reviewing
  - ⁠✅ approved
  - ⁠🛑 changes requested
  - ⁠💬 commented

### Draft PRs

Draft PRs are intended for iteration and refinement before formal team review.

PRs in draft state should not be reviewed unless explicitly requested. This helps avoid spending time on code that is still evolving.

#### Author checklist before requesting review

Before marking a PR as ready for review:

- Run an initial review with GitHub Copilot to catch obvious issues or improvement opportunities
- Address relevant CI failures
- Ensure the PR description clearly explains intent and scope
- If there are visual changes, ensure that the `pr ready for visual snapshots` label is added

> [!IMPORTANT]  
> Use your best judgment when reviewing Copilot comments. Some suggestions may not align with our tech stack, best practices, or conventions.

### Comments

When commenting, it is crucial to provide the (PR) author with the priority/context of each comment, e.g., what must be changed, what's a nice-to-have, etc.

Use the following syntax to shed light on the type of comment:

- `Nit`: minor adjustments that shouldn't prevent merging
- `Suggestion`: alternative approach that shouldn't prevent merging
- `Sidenote`: a relevant note that is not critical to the reviewed PR (should either stem a discussion or an issue/PR to follow-up)
- `Typo`: address typographical errors (these should be fixed before merging)

Be as specific as possible in your comments to offer reasoning and avoid misinterpretation.

If there is a lot of back-and-forth between the reviewer and author, reach out via chat or schedule a call to make sure everyone is on the same page. Once everything is resolved, make sure to summarize the discussion points and resolution in the PR before moving forward.

### Considerations

Focus on the following items while reviewing:

- Consistency (naming, patterns, etc.) 📚
- Adhering to guidelines 🤝📚
- Improvements or alternatives to a solution, if applicable
- Typos and grammar
- PR title adheres to conventional commits
- Ensure all files are relevant to the associated issue
- Ask clarifying questions about changes if you don't understand something. This ensures knowledge sharing and helps identify information that might be useful to add as comments or rename variables/functions.

### Submitting

You can approve a review if there are a couple required changes, as long as they are straightforward. However, make sure to "request changes" if the changes require a second pass from you.

Be explicit in your recommendation of approval. Communicate if a PR is good to merge once comments are addressed or if a follow-up review request should be made prior to merging.

Getting extra pairs of eyes on reviews is always a good idea, but not necessary. If you'd like to get someone else to take a look, please mention them or add them as reviewers. Similarly, if you are unfamiliar with the changes, please call this out to give a better idea on whether additional reviewers may be needed. If you're unsure on who to contact, refer to the [Areas of Focus page](https://confluencewikidev.esri.com/display/Calcite/Areas+of+focus) for guidance.

### Visual snapshots

If the PR's linked issue contains the `visual changes` label **or** the PR contains [visual changes](#visual-changes), once you are ready to run Chromatic to create visual snapshots, add the `pr ready for visual snapshots` label to the PR. Removing and re-adding the label is required to re-run snapshots, e.g. when pushing additional updates.

If visual snapshots are not necessary for the PR (e.g. changes to doc, ci, storybook, etc.), you can add the `skip visual snapshots` label instead. The `skip visual snapshots` label can also be used to prevent re-running Chromatic after pushing minor cleanup changes before merging.

#### Visual changes

Visual changes include issues and/or PR's that introduce a visual alteration that is not backwards compatible. If the change could prevent a visual test from passing, the change should be considered a visual change. Visual changes should be coordinated with designers and have consistency across the design system in mind.

Visual changes can be a standalone change, or be introduced with breaking changes. For instance, [Split button consistent divider across appearances](https://github.com/Esri/calcite-design-system/issues/8142) and [List scales, padding, spacing, and font sizes](https://github.com/Esri/calcite-design-system/issues/7100).
