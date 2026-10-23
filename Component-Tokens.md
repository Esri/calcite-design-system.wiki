---
tags: [tokens]
---

## The Goal

Component tokens define design pattern decisions at the component level. They meet user requirements for a clear and useful component theming and overrides.

While it is possible to create a variable for each style property, we need to balance customization with scale and maintainability. Customer white-labeling should make Calcite Components feel like part of an app while maintaining Calcite design patterns. Component tokens should fall back to semantic tokens; avoid referencing core tokens directly unless an approved edge case requires it.

## Naming Pattern

Read more on the [full naming pattern schema](tokens-naming-schema).

Most component tokens use the following schema parts: [System](tokens-naming-schema#system) (calcite), [tier](tokens-naming-schema#tier) (web-platform), [component](tokens-naming-schema#component), [element](tokens-naming-schema#element), [type](tokens-naming-schema#type), [group](tokens-naming-schema#group), and [state](tokens-naming-schema#state).

### Naming rules

#### General naming rules

- Create as few new component tokens as possible to define the component design pattern and meet approved user use-cases.
- Tokens should be based on the design spec not the component API.
- The system will always be "calcite"
- The tier will always be "web-platform". Component tokens are currently only available for the web platform as CSS variables through Calcite Components. As with other Calcite tokens when converted to CSS variables the tier will not be included.
- `[component]` and `[type]` parts are always required.
- `[state]` is only required when targeting styles of a sub-component or element within the component.
- When a pattern is shared between related components a single token may be used.
- If components are grouped in Figma they should share a design pattern. Tokens shared between these components should use the name of the top-level parent. Tokens defining only design decisions for sub-elements of a specific component may use that specific component name.
- Any tokens used in a component should be documented in the component they affect.

#### Stateful naming rules

- Token state should be "hover", "press" or nothing.
- Having tokens with state is only necessary when targeting sub-components with a state which changes unique from the parent component.
- when targeting <a href="https://www.w3schools.com/css/css_pseudo_classes.asp" target="_blank">pseudo classes</a> use the present tense. `-hover` `-focus` `-press`.
- There may be edge cases which require stateful tokens for slotted elements.
- A state that is shared by `:hover` and `:focus` should use `-hover`
- A state shared by `:focus` and `:active` should use `-press`
- A state which includes `:active` and/or when it's possible to group in component properties like `[selected]` and `[checked]`, use `-press`
- In edge cases where a design pattern may require an additional token for targeting properties like `[checked]` or `[selected]` that can not be covered by a `-press` token, use the past tense. `-checked` `-selected`

## Applying tokens to a component

### Component tokens decision tree

```mermaid
flowchart TD
    add{add a new token. Confirm the naming schema with the Calcite team.}
    use{use existing token}
    deprecate{deprecate the variable}
    pass{Sub-components accept tokens from the parent. Note this in the docs.}
    internal{make an internal domain variable}
    nothing{do nothing. Not tokenizable.}

    A1[Looking at a Calcite component's CSS file]
    A2[Looking at a Calcite component's Figma file]
    B1[this component uses <a href="https://github.com/Esri/calcite-design-system/wiki/Component-Tokens#4-review-component-for-tokenizable-styles">tokenizable styles<sup>*</sup></a>]
    C1[this value is used many times and it would be very helpful to have a single variable representing this value.]
    D1[grouped components/elements share the design pattern/value]
    E2[these elements already have a token]
    F1[sub-components are slotted]
    G1[token naming schema is out of date]
    G2[component needs to override the tokens of the sub-component]
    H1[slotted components are part of a component-group in Figma <em>Example: Tabs, Tab-Title, Tab-Nav, Tab</em>]

    A1 --> B1
    A2 --> B1
    B1 -- No --> C1
    B1 -- Yes --> D1
    C1 -- Yes --> internal
    C1 -- No --> nothing
    D1 -- Yes --> F1
    D1 -- No --> E2

    E2 -- Yes --> G1
    E2 -- No --> add
    F1 -- Yes --> H1
    F1 -- No --> G2
    G1 -- Yes --> deprecate
    G1 -- No --> use
    G2 -- Yes --> add
    G2 -- No --> nothing
    H1 -- Yes --> pass
    H1 -- No --> G2
    deprecate --> add

```

In this example we are following the [CSS variable fallback pattern](tokens-web-platform). This will default to a transparent background-color but will allow consuming apps and components to override `--calcite-button-background-color` when necessary.

### Example

```scss
/* button.scss */
button {
  background-color: var(--calcite-button-background-color, transparent);
}
```

This button's background color will be green.

```css
/* consuming application */
calcite-button {
  --calcite-button-background-color: green;
}
```

### Anti-pattern

This pattern should be avoided as it causes the CSS variable to become unreachable and a customer can not override it from outside the ShadowDOM.

```css
/* button.css */
:host {
  button {
    --calcite-button-background-color: transparent;

    background-color: var(--calcite-button-background-color);
  }
}
```

The resulting background-color will still be **transparent**.

```css
/* consuming application */
calcite-button {
  --calcite-button-background-color: green;
}
```

### Expanded Example

Let's take it a step further. In the case of `calcite-button`, the web-component has several variants set by properties on the HTML or JSElement. Because these changes are only set by changes to the `:host` of the component, we don't need to create unique tokens for each variant. Consuming components and applications can target host variants and do their overrides as needed.

One option is to reassign the style property for every variant.

```scss
/* button.scss */
button {
  background-color: var(--calcite-button-background-color, transparent);
}

:host(:hover) {
  button {
    background-color: var(
      --calcite-button-background-color,
      var(--calcite-color-surface-3)
    );
  }
}
```

But this is a lot of code and can become difficult to maintain over time if there are a lot of variants. An alternative is to set the style property once and then use an internal token to track the internal changes based on the host variant.

```scss
/* button.scss */
button {
  background-color: var(
    --calcite-button-background-color,
    var(--calcite-internal-button-background-color, transparent)
  );
}

:host(:hover) {
  button {
    --calcite-internal-button-background-color: var(--calcite-color-surface-3);
  }
}
```

## Applying sub-component tokens

The above patterns allow a consuming app or component to be able to set tokens by variant or pseudo class on the host if they needed to. In this use case, a `<calcite-button>` exists as a sub-component/element within a new custom component which should respond to a `:hover` and `:active` state unique from the parent component.

### Example

```css
/* my-new-component.css */
calcite-button {
  --calcite-button-background-color: red;

  &:hover {
    --calcite-button-background-color: blue;
  }

  &:active {
    --calcite-button-background-color: green;
  }
}
```

### Expanded example

But in most cases, static values are an anti-pattern and instead these overrides should reference other semantic and component tokens.

```css
/* mycomponent */

calcite-button {
  --calcite-button-background-color: var(
    --calcite-mycomponent-button-background-color,
    var(--calcite-color-brand)
  );

  &:hover {
    --calcite-button-background-color: var(
      --calcite-mycomponent-button-background-color-hover,
      var(--calcite-color-brand-hover)
    );
  }
  &:active {
    --calcite-button-background-color: var(
      --calcite-mycomponent-button-background-color-press,
      var(--calcite-color-brand-press)
    );
  }
}
```

## Documenting tokens

Document component tokens in the TSX file's `DeclareCssProperties` module augmentation, using JSDoc descriptions and metadata. Read more on the [tokens documentation page](Tokens-Documentation#component-tokens).

## Shared tokens

In some edge-cases we do not want to create unique tokens for a component and instead adhere to the design pattern defined by a parent or semantic token.

```mermaid
flowchart TD
    A1{Are components associated in the design pattern?}
    A2{Can it be used independently?}
    B1{Look at the component in Figma.<br />Does it share a visual pattern<br />with associated components?}
    C1{It can share tokens}
    C2{It should have unique tokens}

    A1 --> |Yes| A2
    A1 -->|No| C2
    A2 -->|No| C1
    A2 -->|Yes| B1
    B1 -->|Yes| C1
    B1 -->|No| C2
```

### Example

`--calcite-combobox-background-color` is shared by Combobox and Combobox Item. Document shared tokens in the TSX metadata of each component they affect.

This is also the case for elements in the component which share a pattern. In most use-cases icons in the components should reference the `-text-color` token. In rare cases when Icons should not follow the text color pattern, check if it can use the `-color-accent` pattern. If not, add an `-icon-` element to the naming schema.

## Development best practices

### 1. Make sure to branch off `dev`

Start from the current [`dev`](https://github.com/Esri/calcite-design-system/tree/dev) branch so the latest component implementations, resources, and utilities are used. Do not use the historical component-token rollout branch as a development base.

### 2. Review related component token issues

Review current issues for the component and coordinate scope with the team. [Design token phase II](https://github.com/Esri/calcite-design-system/issues/7180) provides historical rollout context, not a current release schedule.

- If the issue(s) **should be considered for the scope of the effort** either:

  - Assign yourself to the issue, or
  - In the [Core - Design Tokens Teams channel](https://teams.microsoft.com/l/channel/19%3A8be7cb0052e045b2a3138b84781a321a%40thread.skype/Core%20-%20Design%20Tokens?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d&ngc=true) use an existing component chat thread or start a new component chat thread if not yet started.

- **Otherwise, if the issue is not in scope or should be considered at a later time** either:
  - Leave a comment on the same line as the issue, such as "#8967 - out of scope", "#8967 - not planned at this time", etc., or
  - In the [Core - Design Tokens Teams channel](https://teams.microsoft.com/l/channel/19%3A8be7cb0052e045b2a3138b84781a321a%40thread.skype/Core%20-%20Design%20Tokens?groupId=56fae21a-9407-4943-859f-a9bfcf0bbad3&tenantId=aee6e3c9-711e-4c7c-bd27-04f2307db20d&ngc=true) use an existing component chat thread or start a new component chat thread if not yet started.

### 3. Review the Calcite UIKit in Figma for patterns

You can [find the Calcite UIKit on the Esri Figma Community Profile](https://www.figma.com/@esri)

- What tokens are related to this component?
- Are there shared interaction patterns?
- Are the use cases covered by `-hover` and `-press`?
- Is there an `accent` pattern? This is usually `border-input` or `transparent` by default and `-brand`, `-brand-press` when `:active` or `:hovered`.

### 4. Review component for "tokenizable" styles

The most common token styles are colors, shadow, and radius. However some components may need to have additional tokens to meet user requirements. While some components already have tokens, many do not. Use the UIKit, your own intuition, as well as feedback from the team to decide how many tokens you need to create to apply styles to the following CSS properties across the component.

- `background-color`
- `border-color`
- `color` (text-color)
- `box-shadow` (shadow)
- `border-radius` (corner-radius)

> [!NOTE]
> The custom property name does not need to match the corresponding CSS property. In the list above, the preferred name for the component token is suggested in parenthesis, allowing for more flexibility and contextual naming.

### 5. Update component SCSS to use CSS variable tokens

`[property]: var([component-token], var([semantic-token/fallback]));`

Sometimes it's useful to utilize `-internal-` domain tokens. These are not considered official Calcite Design Tokens and are for developer convenience. If a pattern is observed in `-internal-` tokens. Bring it up to the team for consideration to be moved to a Calcite Design Token. [Read more about internal tokens here](https://github.com/Esri/calcite-design-system/wiki/tokens-getting-started#internal-variables).

### 6. Write tests

#### E2E

- Use `themed` from `src/tests/common`
- If a token does not apply in the default context, add a new `describe` block
- Supply a setup callback using `mount()` for each configuration

Starter template

```ts
import { mount } from "@arcgis/lumina-compiler/testing";
import { describe } from "vitest";
import { themed } from "../../tests/common";

describe("theme", () => {
  describe("default", () => {
    themed(() => mount("calcite-component"), {});
  });
});
```

Example

```tsx
import { h } from "@arcgis/lumina";
import { mount } from "@arcgis/lumina-compiler/testing";
import { describe } from "vitest";
import { themed } from "../../tests/common";
import { CSS } from "./resources";

describe("theme: indicators", () => {
  themed(
    () =>
      mount(
        <>
          <calcite-action id="with-text" indicator text="Add" />
          <calcite-action id="with-icon" indicator icon="plus" />
        </>,
      ),
    {
      "--calcite-action-indicator-color": [
        {
          selector: "#with-text",
          shadowSelector: `.${CSS.indicatorWithoutIcon}::after`,
          targetProp: "backgroundColor",
        },
        {
          selector: "#with-icon",
          shadowSelector: `.${CSS.indicatorWithIcon}::after`,
          targetProp: "backgroundColor",
        },
      ],
    },
  );
});
```

This checks one token on pseudo-elements in two component instances. See [Tokens Testing](Tokens-Testing#e2e) for hover and press examples and the [helper source](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/tests/common/themed.ts) for supported configuration.

#### Storybook

1. Find or create a component file in `packages/components/src/custom-theme/[component].ts`;
1. Use named exports and tagged template literals with `html` formatting to define the test component templates.
1. Export an object of component tokens with the token name in camelCase as the key and an empty string as the value.
1. Make sure the component templates are imported into `packages/components/src/custom-theme.stories.ts` and included in the `kitchenSink` template and the default exported `args`.

```ts
import { html } from "../../support/formatting";

export const actionTokens = {
  calciteActionBackgroundColor: "",
  calciteActionBackgroundColorHover: "",
  calciteActionBackgroundColorPress: "",
  calciteActionTextColor: "",
  calciteActionTextColorPress: "",
};

export const actionBarTokens = {
  calciteActionBarExpandedMaxWidth: "",
  calciteActionBarItemsSpace: "",
};

export const actionBar = html`<calcite-action-bar
  layout="horizontal"
  style="width:100%"
>
  <calcite-action-group>
    <calcite-action text="Add" icon="plus"> </calcite-action>
    <calcite-action text="Save" icon="save"> </calcite-action>
    <calcite-action text="Layers" icon="layers"> </calcite-action>
  </calcite-action-group>
  <calcite-action-group>
    <calcite-action text="Add" icon="plus"> </calcite-action>
    <calcite-action text="Save" active icon="save"> </calcite-action>
    <calcite-action text="Layers" icon="layers"> </calcite-action>
  </calcite-action-group>
  <calcite-action slot="actions-end" text="hello world" icon="layers">
  </calcite-action>
  <calcite-action slot="actions-end" text="More information" icon="information">
  </calcite-action>
</calcite-action-bar>`;
```

```ts
import {
  actionBar,
  actionTokens,
  actionBarTokens,
} from "./custom-theme/action";

// ...
const kitchenSink = (args: Record<string, string>, useTestValues = false) =>
  html`<div style="${customTheme(args, useTestValues)}">
    <div class="demo">
      <div>${actionBar}</div>
    </div>
  </div>`;

export default {
  title: "Theming/Custom Theme",
  args: {
    ...actionTokens,
    ...actionBarTokens,
  },
};

export const theming_TestOnly = (): string => {
  return kitchenSink(
    {
      ...actionTokens,
      ...actionBarTokens,
    },
    true,
  );
};
```

#### Demo Page

```html
<demo-theme tokens="--calcite-tokens, --calcite-tokens-as-list">
  <!-- component HTML -->
</demo-theme>
```

### Active development and debugging

When adding tokens, components should be fully manually visually tested. You can do this three ways.

1. Demo pages
2. Storybook pages
3. Debug End2End Tests

#### Demo pages

`pnpm start:components`

Use the Vite demo in `packages/components/index.html` for rapid local development and paste in the component scenario to test. **Never commit this scratch page or its temporary scenarios.** It does not cover every use case, so it cannot replace automated tests.

#### Storybook pages

`pnpm --filter @esri/calcite-components screenshot-tests:preview`

Used for Chromatic tests. Before opening a PR, run storybook and manually click through the component's relevant pages to confirm no visual changes

#### E2E Test pages

Run the component's browser tests in interactive Vitest watch mode:

```sh
pnpm --filter @esri/calcite-components test:watch:browser src/components/alert/alert.browser.e2e.tsx
```

Use the browser-mode UI to inspect the rendered component and debug the test. Existing Node/Puppeteer E2E files can use the `Components E2E test {currentFile} (headful)` VS Code launch configuration. New tests should follow the [browser-mode testing conventions](Testing-Conventions#browser-mode-guidelines).

## PR Reviews

1. When submitting PR reviews, also ensure [Kitty](https://github.com/geospatialem) and [Ditwan](https://github.com/ditwanp) review your PR for documentation updates **prior to merging in changes** to the `dev` branch to ensure documentation consistency across all components.

2. Once the PR has been merged, follow the [issue verification process](Issue-Verification) and record the actual version containing the change. Notify the team in the Core - Design Tokens Teams channel when coordination is needed.

## Working Examples

### Accordion

Accordion & Accordion Item are directly related and so can be done together. After reviewing the Figma file it was determined that although there were several different instances of text-color and background-color being applied, only a few actual color values were used. This was simplified down to five tokens and applied to both components.

[Accordion token implementation](https://github.com/Esri/calcite-design-system/pull/9861)

### Action

All Action components, Action, Action Bar, Action Group, Action Menu, and Action Pad share many of the same design patterns and therefore should share a lot of the base action tokens. However, several of the more complex action components have their own additional tokens on top of Action.

[Action token implementation](https://github.com/Esri/calcite-design-system/pull/10058)

### Icon

Icon is used in all kinds of places. Here most of the work was a quick find-replace of the old `--calcite-ui-icon-color` token in favor of `--calcite-icon-color` including in the Calcite Tailwind presets file. This also included removal of some overrides of the `--calcite-icon-color` token where it was unnecessary and was blocking theming when Storybook tests were run.

[Icon token implementation](https://github.com/Esri/calcite-design-system/pull/10062)
