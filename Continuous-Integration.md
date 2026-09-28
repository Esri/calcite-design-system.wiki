---
tags: [ci, tooling]
---

This page provides a quick overview of the GitHub Actions workflows used in the Calcite [[monorepo]], grouped by purpose with short descriptions of what each one does.

## Workflows by Purpose

### Release & Publishing

- **[Deploy Latest](../blob/dev/.github/workflows/deploy-latest.yml)**  
  Runs release-please for release branches, publishes latest packages to npm, uploads release assets, and opens a PR to sync release changes back to `dev`.

- **[Deploy Prerelease](../blob/dev/.github/workflows/deploy-prerelease.yml)**  
  Publishes prerelease builds (such as `next`/`rc` flows), deploys prerelease Storybook artifacts, and sends Teams deployment notifications.

- **[clean-changelog](../blob/dev/.github/workflows/remove-prerelease-changelog-entries.yml)**  
  Cleans prerelease changelog entries on release-please branches and pushes the cleanup commit.

---

### Pull Request Validation & Automation

- **[PR Bot](../blob/dev/.github/workflows/pr-bot.yml)**  
  Automatically assigns PR authors and applies commit type labels.

- **[Semantic PR](../blob/dev/.github/workflows/pr-semantic.yml)**  
  Enforces semantic PR title conventions (Conventional Commit style types plus custom types).

- **[PR title is not truncated (...)](../blob/dev/.github/workflows/pr-untruncated.yml)**  
  Validates that PR titles are not truncated.

- **[E2E](../blob/dev/.github/workflows/pr-e2e.yml)**  
  Runs build + CI tests for testable PR changes; if changes are not testable (for example docs-only), it adds `skip visual snapshots`.

- **[Icon Team Diff Check](../blob/dev/.github/workflows/icons-diff-check.yml)**  
  Detects whether a PR contains icon changes and applies icon team review logic when appropriate.

- **[PR T9n](../blob/dev/.github/workflows/pr-t9n.yml)**  
  Auto-assigns reviewers for PRs targeting the `translations-dev` branch.

- **[PR Merged](../blob/dev/.github/workflows/pr-merged.yml)**  
  Runs after merged PRs to update milestone state and create Monday.com refactor tasks for PRs labeled `refactor`.

- **[Remove PR from changelog](../blob/dev/.github/workflows/omit-pr-from-changelog.yml)**  
  Omits a pull request from the changelog when it has been marked with the appropriate indicator to be excluded from changelog entries.

- **[Chromatic](../blob/dev/.github/workflows/chromatic.yml)**  
  Builds Storybook and runs/publishes visual snapshot checks in Chromatic (or marks checks as skipped when `skip visual snapshots` is present).

---

### Issue Management & Project Operations

- **[Update Issue Metadata](../blob/dev/.github/workflows/issue-update-metadata.yml)**  
  Automatically applies issue metadata labels (product, package, priority, regression, component) and adds issues to backlog tracking.

- **[Issue Notifications](../blob/dev/.github/workflows/issue-notifications.yml)**  
  Sends targeted team notifications when specific issue labels are applied (installed, spike complete, ready for dev, new component, icon request).

- **[Monday.com Issue Sync](../blob/dev/.github/workflows/issue-monday-sync.yml)**  
  Syncs issue changes between GitHub and Monday.com.

- **[Add Unblocked Comment to Issue](../blob/dev/.github/workflows/unblocked-issue-comment.yml)**  
  Adds an “unblocked” follow-up comment when all blocking issues are closed.

- **[Close Need More Info Issues](../blob/dev/.github/workflows/close-needs-more-info-issues.yml)**  
  Runs on a schedule/manual trigger to close issues that has not received more clarifying information from original poster.

- **[Track Milestone Estimates](../blob/dev/.github/workflows/track-milestone-estimates.yml)**  
  Generates and uploads milestone estimate data artifacts when issues/milestones close (or on manual run).

---

### Security & Quality Signals

- **[CodeQL](../blob/dev/.github/workflows/codeql-analysis.yml)**  
  Performs GitHub CodeQL security and code scanning on target branches and on schedule.

---

### Scheduled Maintenance & Repository Upkeep

- **[Schedule Updates](../blob/dev/.github/workflows/schedule-updates.yml)**  
  On schedule/manual run, opens automated PRs for Browserslist DB updates and third-party notices updates.

- **[Handle stale issues and pull requests](../blob/dev/.github/workflows/stale.yml)**  
  Marks inactive pull requests and issues as stale after the configured inactivity period.

- **[Update Contributors](../blob/dev/.github/workflows/contributors.yml)**  
  Updates the contributor list in `README.md` and opens an automated PR.

- **[Update Issue Template Components](../blob/dev/.github/workflows/update-components.yml)**  
  Refreshes component lists used by issue templates and opens an automated PR.
