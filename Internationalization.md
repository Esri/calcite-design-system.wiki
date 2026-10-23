# Internationalization (i18n)

Typically, components allow users to supply text values via slots and attributes, but there are cases where components need to take additional steps to support internationalization.

## Formatting

Follow the [Web GIS Intl guide](https://webgis.esri.com/references/toolkit/intl) for locale-aware APIs and utilities. Use the component's current locale when formatting values; the [`useT9n` locale guidance](https://webgis.esri.com/references/lumina/controllers/useT9n#accessing-current-locale-information) explains the distinction between the requested locale and the translation-bundle locale.

### Styling/Layout

Follow the [Lumina direction guide](https://webgis.esri.com/references/lumina/controllers/useDirection): prefer logical CSS properties and `:dir()` selectors, and use a direction controller only when JavaScript needs direction information. Existing Calcite implementations may use the internal `getElementDir` helper and `CSS_UTILITY.rtl` for direction-dependent styles.

## Translation (t9n)

The following section covers how to add built-in translation support to components.

### `useT9n` pattern

Follow the [Lumina `useT9n` guide](https://webgis.esri.com/references/lumina/controllers/useT9n) for bundle layout, loading, overrides, and locale changes, including [sharing strings with internal sub-components](https://webgis.esri.com/references/lumina/controllers/useT9n#sharing-strings-between-parent-and-sub-component). See the [Web GIS translation process](https://webgis.esri.com/sdk/contributing/translations) for shared coordination and string-freeze guidance.

For Calcite:

1. Use Calcite's package-specific [`useT9n` controller](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/controllers/useT9n.ts) and an existing translated component as a reference.
2. Add coverage with the `t9n` common test helper.
3. Follow the Calcite [Translation Build Process](https://devtopia.esri.com/WebGIS/calcite-design-system/wiki/Calcite-Translations-Build-Process) for repository-specific bundle and manifest steps. Do not assume Web GIS SDK's automatic manifest generation applies to this repository.

#### Notes

- List of supported locales can be found on our [Localization support page](https://developers.arcgis.com/calcite-design-system/localization/#locale-support).
- For placeholder substitution and formatting, follow the [Intl string-substitution guidance](https://webgis.esri.com/references/toolkit/intl#performing-string-substitution). Use expressive placeholder names to give translators context.
- Use [Conventional Commit PR titles](https://webgis.esri.com/sdk/contributing/commits#conventional-commits), retaining [Calcite's release-aware types and scopes](https://github.com/Esri/calcite-design-system/blob/dev/CONTRIBUTING.md#commit-message-format).
