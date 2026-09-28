---
tags: [tokens]
---

# Documenting tokens

Design tokens should be self documenting through their [naming schema](tokens-intro#naming-tokens), however it is often important to include additional details useful to customers and contributors. 

## Semantic tokens

Additional details can be added to a token's optional `description` property in `calcite-design-tokens.

```yml
name: "calcite.semantic.color.foreground.1"
description: "Usually defines the default background color of neutral components."
```

## Component tokens

Component tokens can be documented in a component's TSX file using JSDoc syntax. Public tokens should be documented at the top of the file before the class declaration, following the below `module`/`interface` structure.

Each token can then be added as a `"--[token-name-for-the-web]": [type]` field, using JSDoc above it for the description and metadata.

```tsx
declare module "@arcgis/lumina" {
  interface DeclareCssProperties {
    /**
     * Specifies the component's background color.
     * @public
     * @since 6.0.0
     * @default "var(--calcite-color-surface-2)"
     */
    "--calcite-component-background-color": "*";
    /**
     * Specifies the component's `heading` background color.
     *
     * @deprecated in v5.2.0, removal target v7.0.0 - Use `--calcite-component-background-color` instead.
     */
    "--calcite-component-header-background-color": "*";
  }
}
```

The type of the token follows the [CSS syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/@property/syntax) convention. It will render in generated documentation as an MDN documentation link for the specified syntax.

- `CssSyntax<>` is a helper for declaring which CSS syntax the variable supports
- If all syntax is permitted, use the `"*"` string as the type (matching the [CSS syntax convention](https://developer.mozilla.org/en-US/docs/Web/CSS/@property/syntax))
- Types are only used for documentation, helping humans and AI have an idea of what the property accepts
- Types are not used for type checking, although visible in VSCode

### Preferred Formats

Often token behavior depends on specific properties or states. Follow the formats below.
* For specific properties: `When `[prop]` and/or `[prop]`, [token behavior]`
* For specific states (e.g., active, hover, etc.): `[token behavior] when [state]`
* For specific properties and specific states combined: `When `[prop]` and/or [state], [token behavior]`

### Example

```tsx
/* mycomponent */
declare module "@arcgis/lumina" {
  interface DeclareCssProperties {
    /**
     * Specifies the component's background color.
     */
    "--calcite-mycomponent-color-background": "*";
    /**
     * Specifies the background color of the component's button.
     */
    "--calcite-mycomponent-button-color-background": "*";
    /**
     * Specifies the background color of the component's button when hovered or focused.
     */
    "--calcite-mycomponent-button-color-background-hover": "*";
    /**
     * Specifies the background color of the component's button when active or pressed.
     */
    "--calcite-mycomponent-button-color-background-press": "*";
    /**
     * When `selected`, specifies the color of the component's icon.
     */
    "--calcite-mycomponent-selected-icon-color": "*";
    /**
     * When `selected` or active, specifies the color of the component's button.
     */
    "--calcite-mycomponent-button-color-active": "*";
  }
}
```
