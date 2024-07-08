---
tags: [tokens]
---

# Calcite Tokens platform output

Calcite Core and Global tokens are currently provided for the following platforms.

* Web
  * [CSS](#css)
  * SCSS
  * JSON
  * JS
* Figma

## CSS

Tokens are utilized within Calcite Component as CSS variables to allow for customization of Calcite web components with a client side API. Component tokens are currently **only** available by importing Calcite Components. When tokens are built for the CSS web platform empty or "default" parts of the naming schema are ignored and the `tier` is removed from the name as each set of tokens under a tier is generated into a single file under the tier name `global = global.css`. 

```mermaid
flowchart TD
    note("This is a reference to a core variable")-.->token

    subgraph one
        system('calcite') --> token
        tier('global') --> token
        type('color') --> token
        group('foreground') --> token
        scale('1') --> token
    end
    subgraph two
        token["`{calcite.core.color.neutral.blk.000}`"]
        tokenTransformer{{ Token Transformer }}
        cssToken("--calcite-color-foreground-1: #ffffff;")
        token-->tokenTransformer-- global.css -->cssToken
    end

    style system fill:#beb
    style tier fill:#bbf
    style type fill:#bff
    style group fill:#ccc
    style scale fill:#000
```

### CSS variable fallback pattern

CSS variables allow for fallbacks as the second optional argument. 

`[CSS style property]: var([calcite-component-variable], var([deprecated-calcite-variable], [default-value-of-calcite-component-token]));`

Results in something like

`background-color: var(--calcite-button-background-color, var(--calcite-el-color-background, var(--calcite-internal-button-background-color)));`

### Allowing overrides

To support customer styling of Calcite Components, Calcite tokens should not be directly assigned from withing a component's ShadowDOM styles.

#### Anti-pattern

This CSS variable is unreachable and a customer can not override it from outside the ShadowDOM.

```css
:host {
    button {
        --calcite-button-background-color: blue;

        background-color: var(--calcite-button-background-color, var(--calcite-el-color-background, var(--calcite-internal-button-background-color)));
    }
}
```

The resulting background-color will still be **blue**.

```html
<calcite-button style="--calcite-button-background-color: green">
```

#### Preferred variable pattern

In this example we are following the CSS variable fallback pattern. This will still default to a blue background-color but will allow customers and consuming applications to override `--calcite-button-background-color` when necessary.

```css
:host {
    button {
        background-color: var(--calcite-button-background-color, var(--calcite-el-color-background, var(--calcite-internal-button-background-color, blue)));
    }
}
```

This button's background color will be green.

```html
<calcite-button style="--calcite-button-background-color: green">
```