# GitHub Secrets
Explanations for the [repo's GitHub Secrets](https://github.com/Esri/calcite-design-system/settings/secrets/actions).

#### ADMIN_TOKEN
This is a user's PAT (currently `calcite-admin`) with repo scope. The user needs to have admin privilege , since it is used for next releases. It is also used for other actions, such as pull request checks, since the default [GITHUB_TOKEN cannot trigger other workflows](https://docs.github.com/en/actions/using-workflows/triggering-a-workflow#triggering-a-workflow-from-a-workflow).

#### NPM_TOKEN
This is a user's NPM token (currently `jcfranco`). The user needs to be a member of Esri's NPM org. The token is used for next releases.

#### NEXT_RELEASE_ENABLED
An easy way to disable next releases without having to change code. [Next releases will only occur if this value is `true`](https://github.com/Esri/calcite-design-system/blob/main/.github/workflows/deploy-next.yml#L31).

#### TEAMS_WEBHOOK_URI_BUILD
A [Teams webhook URI](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook) for the private Calcite Components Build channel. It is [used in the next release workflow](https://github.com/Esri/calcite-design-system/blob/main/.github/workflows/deploy-next.yml#L36-L44).

#### TEAMS_WEBHOOK_URI_RELEASE
A [Teams webhook URI](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook) which notifies the Calcite Components channel after releases. It is [used in this workflow](https://github.com/Esri/calcite-design-system/blob/main/.github/workflows/teams-release-msg.yml).

#### ISSUE_VERIFIERS 
A comma separated list of GitHub usernames containing the users who verify installed issues. The workload will be split evenly.
- Current value: `geospatialem`
