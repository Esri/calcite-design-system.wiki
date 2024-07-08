---
tags: [tokens]
---

# Getting Started with Tokens

## Using Global tokens in Calcite Components

In the following section you will see the words `CSS variables` and `Calcite tokens` used somewhat interchangeably. That is because within the Calcite web component library Calcite Design Tokens are applied as CSS variables. Tokens are also available as SCSS and JavaScrip variables but should be used sparingly and only in edge-cases where other tokens are not available or do not semantically apply. When core tokens are used, log it and bring it up with the Calcite team.

### Adding tokens to a Calcite Component

1. Are there existing CSS Variables?
    - Reference the component's doc page on [https://developers.arcgis.com/calcite-design-system/components/]
    - go to the styles section and check for existing documented tokens.
    - Do existing variables match the token naming schema?
      - Yes? Skip it.
      - No?
        - Confirm the variable is deprecated component's Sass file doc.
        - Check if there is a replacement token (some may not have a replacement).
        - Confirm both the deprecated prop and the replacement prop pass tests and achieve the same result  
1. Are there existing style properties in the Component cSS with values that should be updated to use a token?
1. What level api tier of token should be used?
    - core : new raw value
    - component: an internal or public component-token
    - global:  reference only global tokens applied across the app.
1. Do the component tokens have tests?
    - E2E tests
    - Demo tests
    - Deprecated variables included?

### Best practices

1. Consider the theming experience for our customers.
    1. Follow a [CSS variable fallback pattern](/tokens-platforms#css-variable-fallback-pattern).
    1. [Do not set the Calcite Component Token CSS variables within the web-component code](/tokens-platforms#css-variable-fallback-pattern).
1. only set CSS style properties once.
    1. use `-internal-` domain CSS variables to set CSS properties in Calcite Components that change across modifiers. This allows easier tracking of visual patterns.
1. try to limit the creation of new tokens.
1. [document component tokens](/tokens-documentation#component-tokens) in the relevant Calcite Component SCSS file using the JSDocs syntax under `CSS Custom Properties`.
1. old variables should be tagged with `[Deprecated]` and the new preferred token indicated in the documentation.

### Calcite Component Token Example

This shows examples of documenting tokens , deprecating old tokens, and applying tokens as CSS variables using a fallback pattern.

```scss
/*
 * CSS Custom Properties
 *
 * These properties can be overridden using the component's tag as selector.
 *
 * @prop --calcite-button-background-color: Specifies the background color of the component.
 * @prop --calcite-el-color-background: [Deprecated] Specifies the background color of the component. Use `--calcite-button-background-color` instead.
 */

/* button.scss */
button, a {
    background-color: var(--calcite-button-background-color, var(--calcite-el-color-background, var(--calcite-internal-button-background-color)));

    &:hover,
    &:focus {
        --calcite-internal-button-background-color: var(--calcite-button-background-color-hover, var(--calcite-internal-button-background-color));
    }

    &:active, {
        --calcite-internal-button-background-color: var(--calcite-button-background-color-active, var(--calcite-internal-button-background-color));
    }
}

:host {
    button, a {
        --calcite-internal-button-background-color: var(--calcite-color-foreground-1);
    }
}

:host([kind="brand"]) {
    button, a {
        --calcite-internal-button-background-color: var(--calcite-color-brand);

        &:hover,
        &:focus {
            --calcite-internal-button-background-color: var(--calcite-color-brand-hover);
        }

        &:active {
            --calcite-internal-button-background-color: var(--calcite-color-brand-press);
        }
    }
```

### Calcite Component Token E2E Test Example

Test component tokens using the themed common test helper. Read more about testing here.

```ts
describe("theme", () => {
    themed('calcite-button', {
       "--calcite-button-background-color": {
            shadowSelector: 'button',
            targetProp: "backgroundColor",
        },
        "--calcite-button-background-color-hover": {
            shadowSelector: 'button',
            targetProp: "backgroundColor",
            state: 'hover'
        }
        "--calcite-button-background-color-active": {
            shadowSelector: 'button',
            targetProp: "backgroundColor",
            state: { press: { attribute: "class", value: CSS.button } },
        }
    }
}
```

### Calcite Component Token Demo Example

```html
<demo-theme tokens="--calcite-button-background-color, --calcite-button-background-color-hover, --calcite-button-background-color-active"><calcite-button kind="inverse" scale="l"> Button </calcite-button></demo-theme>
```

## Import

Core and Global Tokens are provided via a node module.

```bash
npm install @esri/calcite-design-tokens;
```

Then you can use them in a project.

```css
@import "@esri/calcite-design-tokens/css/global";

:root {   --my-custom-token: var(--calcite-color-brand); }
```

If you want to use core tokens in a Calcite Component you should import them via SCSS.

```SCSS
@import ~"@esri/calcite-design-tokens/scss/core";

:root {   --my-custom-token: $coreColorNeutralBlk000; }
```

[Learn more about the supported platforms here.](/tokens-platforms)