---
tags: [tokens]
---

# Documenting tokens

Design tokens should be self documenting through their naming schema, however it is often important to include additional details useful to customers and contributors. These additional details can be added to a token's description.

## Component tokens

Component tokens can be documented in a component's SCSS file us JSDocs syntax. Public tokens should be documented at the top of the SCSS page in a comment block that always starts with `CSS Custom Properties`

```scss
/**
 * CSS Custom Properties
 *
 * These properties can be overridden using the component's tag as selector.
 *
 */
```

Each token can then be added as a `@prop --[token-name-for-the-web]`.

`* @prop --calcite-button-background-color: Specifies the background color of the component.`