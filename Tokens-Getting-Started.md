---
tags: [tokens]
---

# Getting Started with Tokens

## Using tokens in Calcite Components

In the following section you will see the words `CSS variables` and `Calcite tokens` used somewhat interchangeably. That is because within Calcite Components, Calcite Design Tokens are applied as CSS variables. Tokens are also available as SCSS and JavaScript variables but should be used sparingly and only in edge-cases where other tokens are not available or do not semantically apply. If you import Core tokens directly, log it and bring it up with the Calcite team.

Apply semantic tokens directly when only the semantic theming API should apply.

```css
background-color: var(--calcite-color-surface-2);
```

### Custom theming

Or, to allow more customization, provide a public component token using the [CSS variable fallback pattern](Tokens-Web-Platform#css-variable-fallback-pattern). If you are providing a component token, be sure to [document it](Tokens-Documentation).

```css
background-color: var(
  --calcite-component-background-color,
  var(--calcite-color-surface-2)
);
```

### Internal variables

If multiple modifiers on the host should share a value, or a variable would improve readability and developer experience but is not a property or element we want to encourage theming of, use an `-internal-` variable. This follows the best practice "only set a CSS style property once." Unless you are setting the value of an `-internal-` variable, all default values should reference semantic tokens. If you come across a static value which does not align to our design patterns, double-check with design that the value is necessary to meet an edge case.

```css
div {
  background-color: var(
    --calcite-component-background-color,
    var(--calcite-internal-component-background-color)
  );
}

:host([modifier1]) {
  --calcite-internal-component-background-color: var(--calcite-color-surface-2);
}

:host([modifier2]) {
  --calcite-internal-component-background-color: var(--calcite-color-surface-4);
}
```

### Best practices

1. Consider the theming experience for our customers
   1. Follow a [CSS variable fallback pattern](Tokens-Web-Platform#css-variable-fallback-pattern)
   1. Do not set the Calcite Component Token CSS variables within the web-component code
1. Only set CSS style properties once
1. Limit public tokens
1. [Document component tokens](Tokens-Documentation#component-tokens)
1. Old variables should be tagged with `@deprecated` and indicate the new preferred token

### Calcite Component Token Example

This shows examples of documenting tokens, deprecating old tokens, and applying tokens as CSS variables using a fallback pattern.

```tsx
/* button.tsx */
declare module "@arcgis/lumina" {
  interface DeclareCssProperties {
    /**
     * Specifies the component's background color.
     * @public
     * @since 6.0.0
     */
    "--calcite-button-background-color": "*";
    /**
     * Specifies the component's background color.
     * @deprecated in v5.2.0, removal target v7.0.0 - Use `--calcite-button-background-color` instead.
     */
    "--calcite-el-color-background": "*";
  }
}
```

```scss
/* button.scss */
button,
a {
  background-color: var(
    --calcite-button-background-color,
    var(
      --calcite-internal-button-background-color,
      var(--calcite-color-transparent)
    )
  );
}

:host([kind="brand"]) {
  --calcite-internal-button-background-color: var(--calcite-color-brand);

  button,
  a {
    &:hover {
      --calcite-internal-button-background-color: var(
        --calcite-color-brand-hover
      );
    }

    &:active {
      --calcite-internal-button-background-color: var(
        --calcite-color-brand-press
      );
    }
  }
}
```

### Calcite Component Token E2E Test Example

Test component tokens using the `themed` common test helper. Read more about testing [here](Tokens-Testing#component-tokens).

```tsx
import { h } from "@arcgis/lumina";
import { mount } from "@arcgis/lumina-compiler/testing";
import { describe } from "vitest";
import { themed } from "../../tests/common";
import { CSS } from "./resources";

describe("theme", () => {
  themed(() => mount(<calcite-button iconStart="layer" iconEnd="layer" />), {
    "--calcite-button-icon-color": [
      {
        shadowSelector: `.${CSS.iconStart}`,
        targetProp: "color",
      },
      {
        shadowSelector: `.${CSS.iconEnd}`,
        targetProp: "color",
      },
    ],
    "--calcite-button-background-color": {
      shadowSelector: "button",
      targetProp: "backgroundColor",
      state: "hover",
    },
    "--calcite-button-border-color": {
      shadowSelector: "button",
      targetProp: "borderColor",
      state: "focus",
    },
  });
});
```

An array checks multiple elements using the same token; `state` exercises a token during an interaction. See [more detailed state configuration](Tokens-Testing#e2e) and the [helper source](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/tests/common/themed.ts) for supported options.

### Calcite Component Token Demo Example

```html
<demo-theme
  tokens="--calcite-button-background-color, --calcite-button-border-color, --calcite-button-corner-radius, --calcite-button-icon-color, --calcite-button-loader-color, --calcite-button-shadow, --calcite-button-text-color"
>
  <calcite-button kind="inverse" scale="l">Button</calcite-button>
</demo-theme>
```

## Importing tokens in other contexts

## Core & Semantic tokens

If you are working outside `calcite-design-system`, core and semantic tokens are provided via a node module.

```bash
npm install @esri/calcite-design-tokens
```

And you can use them in a project.

```css
@import "@esri/calcite-design-tokens/dist/css/index.css";

:root {
  --my-custom-token: var(--calcite-color-brand);
}
```

```js
import { calciteColorBrand } from "@esri/calcite-design-tokens/dist/es6/semantic.js";

const myColor = calciteColorBrand.light;
```

## Component tokens

Component tokens are available through Calcite Components.

[Learn more about the supported platforms here.](Tokens-Web-Platform)
