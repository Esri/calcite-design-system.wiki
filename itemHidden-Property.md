---
tags: [developer, property]
---

## Description

The internal `itemHidden` property [was introduced](https://github.com/Esri/calcite-design-system/pull/10983) to avoid programmatically displaying items that were hidden by the user of the component through the `hidden` property, whether set through JS or HTML.

The code uses `itemHidden` internally to hide/display items, such as when filtering items by a text string. The consumer's `hidden` property takes precedence: an item remains hidden while that property is `true`, even if filtering clears `itemHidden`. A consumer can show the item again by clearing `hidden`, provided the internal state also permits it.

The `itemHidden` property is only supported in the Combobox, Stepper, and Table components. It is marked `@private` and should not be set by application code.
