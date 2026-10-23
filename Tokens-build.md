---
tags: [tokens, build, style-dictionary, sd-transforms]
---

This page describes the structure of the design tokens build comprising of [`style-dictionary`](https://styledictionary.com/), [`@tokens-studio/sd-transforms`](https://github.com/tokens-studio/sd-transforms/) and tokens source via Tokens Studio plugin for Figma.

# Building token outputs

From the repository root, build the core and semantic token outputs:

```sh
pnpm --filter @esri/calcite-design-tokens build
```

For iterative development, run `pnpm --filter @esri/calcite-design-tokens build:watch`. Wait for the initial build before running tests, which read the generated `dist` files. See [Tokens Testing](Tokens-Testing#core-and-semantic-tokens) for test and snapshot-update commands.

# Structure

- `packages/design-tokens/`
  - `src/`
    - `build/`
    - `config/`
    - `tokens/`
    - `types.ts`
  - `tests/`

## `build`

Custom tooling to generate the tokens build. These are based on `style-dictionary` and `@tokens-studio/sd-transforms`, so most of the information needed can be acquired via those sites (see [Additional resources](#additional-resources) below), with the exception of:

- `overrides` – provides hooks to override built-in or 3rd-party utilities (e.g., preprocessors, transforms) if needed (e.g., preserve test snapshots for phased updates or to mitigate breaking changes)
- `shared` – updated via preprocessors to store metadata prior to token merging for future reference
- `utils` – custom utils (e.g., enums, dictionary manipulation, token type lookup)

## `config`

The configuration for each design tokens platform (e.g., css, sass, es6) output (breakpoints, core, semantic).

### Notes

- The color configs (`light`/`dark`) are used as reference for other build utils (e.g., formats)
- The `docs` output is internal.
- The `index` output combines the base semantic assets with themed color assets for web consumers.

## `tokens`

Source of truth for all design tokens.

These files may be updated via the [Tokens Studio Figma plugin](https://tokens.studio/plugin) or directly in code. Any token-file changes must be reviewed by the Calcite Design Team.

## `types`

This contains custom types from the build and extensions of `style-dictionary`.

## `tests`

Contains snapshot tests for the tokens build output.

For more details, see the [tokens testing guide](https://github.com/Esri/calcite-design-system/wiki/tokens-testing).

# Additional resources

- [Style Dictionary](https://styledictionary.com/)
  - [Architecture](https://styledictionary.com/info/architecture/)
  - [API reference](https://styledictionary.com/reference/api/)
  - [Examples](https://styledictionary.com/getting-started/examples/)
  - [Configuration](https://styledictionary.com/reference/config/)
  - [Composite token expansion](https://styledictionary.com/reference/config/#expand)
- [Tokens Studio transformations](https://github.com/tokens-studio/sd-transforms/)

# Notes

- Use the provided APIs as much as possible
- The order of transforms matters
