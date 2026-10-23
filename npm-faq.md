# pnpm FAQ

## What is pnpm, and how is it different from npm?

[pnpm](https://pnpm.io/) is the package manager used to install dependencies, run scripts, and publish packages in the Calcite Design System monorepo. The **npm registry** hosts the published packages; using pnpm does not change where consumers obtain Calcite.

GitHub hosts the source and its Git history. The npm registry hosts versioned packages built from that source.

## Which versions should I use?

Use the Node and pnpm versions declared in the root `package.json` and `mise.toml`, rather than choosing versions independently. See the [monorepo guide](monorepo).

The Calcite monorepo enforces pnpm and tracks `pnpm-lock.yaml`. Do not run `npm install` there or generate a `package-lock.json`. This separate wiki repository still uses npm and `package-lock.json` for its documentation tooling.

## How do I install dependencies and run scripts?

From the monorepo root:

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm test
pnpm start:components
```

`--frozen-lockfile` installs the versions recorded in the lockfile without updating it. If an intentional dependency change requires a lockfile update, use `pnpm install` and commit the manifest and lockfile changes together.

Use [package filtering](https://pnpm.io/filtering) to run a script in one workspace package:

```sh
pnpm --filter @esri/calcite-components test:browser
pnpm --filter @esri/calcite-design-tokens build
```

See [monorepo package scripts](monorepo#package-scripts) for workspace and task-runner details. Dependencies between workspace packages are declared using the [`workspace:` protocol](https://pnpm.io/workspaces#workspace-protocol-workspace).

## How do I add or update a dependency?

Add it to the package that needs it, not automatically to the workspace root:

```sh
pnpm --filter @esri/calcite-components add <package-name>
pnpm --filter @esri/calcite-components add --save-dev <package-name>
```

Calcite also uses [catalogs](https://pnpm.io/catalogs) in `pnpm-workspace.yaml` to share dependency versions. Follow the existing catalog and dependency patterns, review the resulting diff, and include the affected manifests, catalog entries, and lockfile in the change.

For upgrades, review release notes, compatibility, and migration guidance, then run the relevant tests. Automated dependency-update PRs still require review.

## How are Calcite packages published?

Publishing is normally automated. [release-please](https://github.com/googleapis/release-please) manages latest release PRs, while Lerna versions prereleases and generates their changelogs. Follow [Releasing](Releasing) rather than publishing a workspace package independently.

## Do consumers need pnpm?

No. Consumers can use npm, pnpm, or another compatible package manager:

```sh
npm install @esri/calcite-components@latest
pnpm add @esri/calcite-components@latest
```

Commit the consuming project's own lockfile and test upgrades before deploying. Use an exact prerelease version for a reproducible `next` test case.

## Where can I learn more or ask questions?

- [pnpm commands](https://pnpm.io/cli/install)
- [pnpm workspaces](https://pnpm.io/workspaces)
- [About npm packages and modules](https://docs.npmjs.com/about-packages-and-modules)
- Ask development-workflow questions in the Calcite Teams channels.
