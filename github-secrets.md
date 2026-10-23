---
tags: [ci]
---

# GitHub Secrets

Explanations for selected [repo GitHub Actions secrets](https://github.com/Esri/calcite-design-system/settings/secrets/actions).

## ADMIN_TOKEN

This is a user's PAT with repo scope. The user needs to have admin privilege, since it is used for next releases. It is also used for other actions, such as pull request checks, since the default [`GITHUB_TOKEN` cannot trigger other workflows](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#triggering-a-workflow-from-a-workflow).

## NPM_TOKEN

This is a user's NPM token. The user needs to be a member of Esri's NPM org. The token is used for releases.

## NEXT_RELEASE_ENABLED

An easy way to disable next releases without having to change code. [Next releases will only occur if this value is `true`](https://github.com/Esri/calcite-design-system/blob/dev/.github/scripts/publishPrerelease.sh).

## TEAMS_WEBHOOK_URI_BUILD

A [Teams webhook URI](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook) for the private Calcite Components Build channel. It is [used in the prerelease workflow](https://github.com/Esri/calcite-design-system/blob/dev/.github/workflows/deploy-prerelease.yaml).

## ISSUE_VERIFIERS

A comma-separated list of GitHub usernames to notify when issues are installed for verification. The notification script clears the issue's assignees and mentions these users; it does not assign or evenly distribute verification work. See the [verification process](Issue-Verification).
