---
tags: [conventions, dependency, npm, patch, upstream]
---

# Patching packages

When working with external dependencies, it’s not unusual to encounter bugs or missing features while working on milestone issues. If the fix or feature is straightforward, we can patch it locally to avoid blocking progress.

The root `postinstall` script runs [`patch-package`](https://github.com/ds300/patch-package) during `pnpm install` to apply repository patches. Follow its [usage steps](https://github.com/ds300/patch-package#usage) where applicable, and verify the patch applies after a clean install with Calcite's pnpm layout. Do not introduce `package-lock.json` into the monorepo.

Additionally, it’s a best practice to notify the dependency maintainers by opening an issue or submitting a PR. This helps us remove patches in the future and rely on the upstream version.

## Notes

- **_Patching should be done sparingly_**, as they introduce maintenance overhead, especially when dependencies are updated.
- Patches should be placed in the top-level `patches` directory.
- `patch-package`'s README also has additional information about updating and applying patches.

## Examples

- [`sortablejs` patch (add)](https://github.com/Esri/calcite-design-system/pull/8751)
- [`sortablejs` patch (update)](https://github.com/Esri/calcite-design-system/pull/9532)
- [`sortablejs` patch (remove)](https://github.com/Esri/calcite-design-system/pull/10205)
- [`@types/jsdom` patch (add)](https://github.com/Esri/calcite-design-system/pull/9341)
- [`@types/jsdom` patch (update)](https://github.com/Esri/calcite-design-system/pull/10231)
