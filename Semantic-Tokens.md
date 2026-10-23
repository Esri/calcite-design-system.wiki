---
tags: [tokens]
---

# Semantic Tokens

Semantic tokens express shared design decisions, such as spacing, corner radius, typography, and color. They generally reference or compose core token values, allowing a core value to change without changing every semantic use.

Most semantic token sources are in `packages/design-tokens/src/tokens/semantic`. Color tokens are organized into light and dark theme sources and are built into the `light`, `dark`, and `index` platform assets.

For example, `corner-radius.default` references `corner-radius.none`.

## New Semantic Tokens

Because semantic token changes can affect many consumers, all token-file changes require review by the Calcite Design Team. Token pull requests require sign-off from a Calcite Designer and Engineer before merging into `dev`.
