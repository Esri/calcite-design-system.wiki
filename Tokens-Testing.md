---
tags: [tokens]
---

# Tokens Testing

## Core and Semantic tokens

Snapshots of all token build outputs are kept in the `@esri/calcite-design-tokens` package. The tests read generated files from `dist`, so [build the token outputs](Tokens-Build#building-token-outputs) first. From the repository root, run:

```sh
pnpm --filter @esri/calcite-design-tokens build
pnpm --filter @esri/calcite-design-tokens test
```

### Development workflow

In `packages/design-tokens`, run `pnpm build:watch` in one terminal and, after the initial build completes, `pnpm test:watch` in another. This builds source changes and reruns tests against the generated output.

### Updating test snapshots

If you update tokens, snapshot tests will fail after rebuilding. This is expected because the snapshots no longer match the new tokens. After confirming your changes, run `pnpm util:update-test-snapshots` from `packages/design-tokens` to update the snapshots. Commit the updated snapshots along with the token changes.

## Component Tokens

### E2E

Use the `themed` helper from `src/tests/common` in a component's `.browser.e2e.tsx` file.

```ts
import { mount } from "@arcgis/lumina-compiler/testing";
import { describe } from "vitest";
import { themed } from "../../tests/common";
import { CSS } from "./resources";

describe("theme", () => {
  themed(() => mount("calcite-action"), {
    "--calcite-action-background-color-hover": {
      shadowSelector: `.${CSS.button}`,
      targetProp: "backgroundColor",
      state: "hover",
    },
    "--calcite-action-background-color-press": {
      shadowSelector: `.${CSS.button}`,
      targetProp: "backgroundColor",
      state: { press: { attribute: "class", value: CSS.button } },
    },
    "--calcite-action-corner-radius": [
      {
        targetProp: "borderEndEndRadius",
      },
      {
        shadowSelector: `.${CSS.button}`,
        targetProp: "borderEndEndRadius",
      },
    ],
  });
});
```

The `themed` helper accepts a setup callback and a token configuration object. Each token maps to one configuration or an array of configurations. Here, hover changes the button background, the press configuration identifies the interaction target by its class, and the corner-radius token is checked on both the host and its internal button.

Use `selector` to target a particular component instance and `shadowSelector` for an element within it. `state` supports focus and hover shorthand or an explicit interaction target, including a locator. Press states require an explicit target. Refer to the [helper source and types](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/tests/common/themed.ts) for the full API rather than duplicating its signature here. See the [Button example](Tokens-Getting-Started#calcite-component-token-e2e-test-example) for focus and multiple icon targets.

### Chromatic

Design tokens should not make any changes to Chromatic tests unless already approved for breaking changes.

### Demo pages (manual testing)

Manual testing of component tokens should still be conducted when potential breaking changes are introduced.

Use `packages/components/index.html` as a scratch page for local testing only. **Never commit this file or its temporary test scenarios.** There is no shared "theming" section to maintain.

1. Run `pnpm start:components` and add the component scenario to your local `packages/components/index.html`.
1. Wrap the component(s) in `<demo-theme>`.
1. List the relevant tokens in its `tokens` attribute to generate test values, or set specific values with a `style` attribute.
1. Check the component in the demo page.
   1. Open the component in the dev-tools
   1. Do the applied token names make sense?
      1. Do the names give customers a good representation of how they can update the component?
      1. Are names consistent with the Calcite Tokens naming schema?
   1. Do applied tokens make the expected changes? _Example:_ Does `-background-color` change the background color of the component? Does `-indicator` change the color of selection indicator visual elements in the component?

#### Example - set tokens with demo-theme

```html
<demo-theme
  tokens="
    --calcite-button-background-color, 
    --calcite-button-border-color, 
    --calcite-button-corner-radius, 
    --calcite-button-loader-color, 
    --calcite-button-shadow, 
    --calcite-button-text-color, 
    --calcite-button-icon-color"
  ><calcite-button kind="inverse" scale="l">
    Button
  </calcite-button></demo-theme
>
```

#### Example - set tokens with style

```html
<calcite-button
  kind="inverse"
  scale="l"
  style="--calcite-button-background-color: var(--calcite-color-info); --calcite-button-border-color: green; "
>
  Button
</calcite-button>
```
