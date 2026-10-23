---
tags: [developer, conventions]
---

# Global config

The `calciteConfig` global [was introduced](https://github.com/Esri/calcite-design-system/pull/7334) to allow for runtime configuration of `calcite-components`.

The configuration is shared through `globalThis.calciteConfig` across component entry points. This also aligns with the [Maps SDK config pattern](https://developers.arcgis.com/javascript/latest/api-reference/esri-config.html). See the [configuration utility](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/utils/config.ts) for the current options.

Currently, the root of the config object is reserved for options specific to the `calcite-components` package.

```js
globalThis.calciteConfig = {
  logLevel: "warn",
};
```

Set configuration before components initialize; the effective configuration is cached. Supported options include `logLevel` and `focusTrapStack`. The build stamps a read-only `version` value; applications should not set it.

The root is reserved for Components options so future packages can add their own nested options without colliding with existing names. For example:

```js
globalThis.calciteConfig = {
  logLevel: "warn",
  "some-calcite-design-system-package": {
    // Future package options.
  },
};
```

This illustrates future-proofing only; the nested package name and structure are hypothetical, not a supported configuration API.
