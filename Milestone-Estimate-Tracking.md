---
tags: [ci, triage]
---

Calcite uses [estimate labels](https://github.com/Esri/calcite-design-system/labels?q=estimate)
to predict how much time an issue will take, which improves the accuracy of
milestone planning. The [`track-milestone-estimates.yaml`](https://github.com/Esri/calcite-design-system/blob/dev/.github/workflows/track-milestone-estimates.yaml)
workflow compiles the total estimates per milestone for analysis.

## Usage

### GitHub CLI

Use the following `gh` commands to dispatch the workflow and download the
artifacts. You can copy and paste the full code block into your terminal:

```sh
# run the workflow and give GitHub some time to process the request
gh workflow run track-milestone-estimates.yaml --repo Esri/calcite-design-system --ref dev && sleep 5

# get the id of the workflow's most recent run
__run_id="$(
    gh run list --repo Esri/calcite-design-system --workflow=track-milestone-estimates.yaml \
        --json=databaseId --jq='.[].databaseId' --limit=1
)"

# watch the run and download the artifact if it succeeds
gh run watch --repo Esri/calcite-design-system --exit-status "$__run_id" &&
    gh run download --repo Esri/calcite-design-system "$__run_id"
```

The data is saved to the current working directory in both CSV and JSON format.

```sh
open ./milestone-estimates/milestone-estimates.csv
```

### GitHub Website

Use the following steps to [manually run the workflow](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/manually-running-a-workflow)
and [download the run's artifact](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/downloading-workflow-artifacts):

1. Go to the [workflow's page](https://github.com/Esri/calcite-design-system/actions/workflows/track-milestone-estimates.yaml)
2. Open the `run workflow` dropdown on the right side of the screen
3. Click the `Run workflow` button (keep the default branch)
4. Wait for the run to appear at the top of the list (it may take a few
   seconds after clicking the button)
5. Click the `Track Milestone Estimates` title of the first run on the list
6. Wait for the run to complete. An `Artifacts` section will appear at the
   bottom of the page (if not, refresh)
7. Click the download button on the right of the `milestone-estimates` artifact
8. Extract the `milestone-estimates.zip` file in your Downloads directory
9. Open the data, which is provided in both CSV (spreadsheet) and JSON format

### Use the latest workflow run

The workflow will run automatically when an issue or milestone is closed. This means you can
skip dispatching the workflow and download the artifact from the latest run.

- [Website](#github-website) users can skip numbers 2-4,6 in the steps above.

- [CLI](#github-cli) users can run this command instead of the ones above:

  ```sh
  # you can uncomment the --status flag on failure, but the data may be outdated
  gh run download --repo Esri/calcite-design-system "$(
      gh run list --repo Esri/calcite-design-system --workflow=track-milestone-estimates.yaml \
          --json=databaseId --jq='.[].databaseId' --limit=1 # --status=success
  )"
  ```
