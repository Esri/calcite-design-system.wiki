---
tags: [build]
---

# Troubleshoot build errors

Start with the **first actionable error** in the failed task's output, not the final Turbo or pnpm exit summary. Build failures can come from source changes, generated assets, tooling configuration, or dependencies; reinstalling packages is not a universal fix.

## Identify the failing task

1. Find the package and script that failed in the local output or CI logs.
2. Run that package's script locally to isolate the failure:

   ```sh
   pnpm --filter <package-name> <script>
   ```

3. Compare the failed task with the changes on your branch. Address source, type, or configuration errors at the reported location before changing the dependency tree.

When reproducing a CI failure, use the same commit, declared Node/pnpm versions, and relevant environment as the failed job.

## Check prerequisites

- Use the Node and pnpm versions declared in the root `package.json` and `mise.toml`.
- Install dependencies from the repository root using `pnpm install --frozen-lockfile`. Do not use `npm install` or generate `package-lock.json` in the monorepo.
- Check the package's scripts and task dependencies rather than assuming every test automatically builds its inputs. For example, [design-token tests require generated outputs](Tokens-Testing#core-and-semantic-tokens).
- For missing component assets or generated files, run the package's normal build/start script so its preparation steps execute. Avoid committing generated or local scratch files just to make a local build pass.

See [monorepo scripts](monorepo#package-scripts) and the [pnpm FAQ](npm-faq) for package-manager guidance.

## Dependency or lockfile errors

If installation reports an outdated lockfile, inspect the manifest, catalog, and lockfile changes:

```sh
git diff -- package.json pnpm-workspace.yaml pnpm-lock.yaml
git diff -- packages/*/package.json
```

For an intentional dependency update, run `pnpm install` and commit the related changes together. For unintended changes, preserve your work and correct only the erroneous edits. Do not delete the tracked lockfile or replace it with one from another branch or release.

For a missing module, check that it is declared in the package that imports it. pnpm's dependency layout can expose reliance on another package's dependencies. If a platform-specific dependency fails, use the reported package and installed version to find its current troubleshooting guidance rather than applying a workaround for another version.

## If the failure remains unclear

Share the failing commit, package/script, first error, relevant environment details, and reproduction steps in the Calcite Core channel. Distinguish a failure caused by the current change from a pre-existing or CI-only failure.
