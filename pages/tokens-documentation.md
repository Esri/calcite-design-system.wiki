---
tags: [tokens]
---

# Documenting tokens

Design tokens should be self documenting through their [naming schema](tokens-intro#naming-tokens), however it is often important to include additional details useful to customers and contributors. 

## Component tokens

Component tokens can be documented in a component's SCSS file us JSDocs syntax. Public tokens should be documented at the top of the SCSS page in a comment block that always starts with `CSS Custom Properties`.

```scss
/**
 * CSS Custom Properties
 *
 * These properties can be overridden using the component's tag as selector.
 *
 */
```

Each token can then be added as a `@prop --[token-name-for-the-web]: [description]`.

`* @prop --calcite-component-background-color: Specifies the background color of the component.`

```scss
/**
 * CSS Custom Properties
 *
 * These properties can be overridden using the component's tag as selector.
 *
 * @prop --calcite-component-background-color: Specifies the background color of the component.
 *
 */
```

## Global tokens

Additional details can be added to a token's optional `description` property in `calcite-design-tokens.

```yml
name: "calcite.global.color.foreground.1"
description: "Usually defines the default background color of neutral components."
```
