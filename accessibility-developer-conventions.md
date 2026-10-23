---
tags: [a11y, conventions]
---

# Accessibility Developer Conventions

<details>
    <summary>Table of Contents</summary>

- [1. Shadow DOM](#1-shadow-dom)
- [2. Tests](#2-tests)
  - [Adding a test](#adding-a-test)
    - [Failed test example](#failed-test-example)
  - [How to test](#how-to-test)
- [3. Storybook](#3-storybook)
  - [Adding a new story](#adding-a-new-story)

</details>

## 1. Shadow DOM

Broken associations between the Shadow DOM and global light DOM can break accessibility semantics.

```html
<!-- Inaccessible example due to the Shadow DOM and global light DOM -->
<label for="four">four - broken cross boundary</label>
<ui-input-broken id="four"></ui-input-broken>
```

In this example, if we were to wrap an input in our web component but want to associate a label to the element, we would break the association. First, the `id` in this template will refer to the `ui-input-broken`, not the input contained within. We could change the attribute not to use `id` and pass it into the inner input `id`.

```ts
const template = document.createElement("template");
template.innerHTML = `
  <style>
    :host {
    }
  </style>

  <div>
    <input id="" />
  </div>
`;
class UIInputBroken extends HTMLElement {
  static get observedAttributes() {
    return ["input-id"];
  }

  constructor() {
    super();
    this.attachShadow({ mode: "open" });
    this.shadowRoot.appendChild(template.content.cloneNode(true));
  }

  attributeChangedCallback(attrName, oldValue, newValue) {
    console.log(newValue);
    if (attrName === "input-id") {
      this.shadowRoot.querySelector("input").setAttribute("id", newValue);
    }
  }
}

customElements.define("ui-input-broken", UIInputBroken);
```

ID-based associations do not automatically cross shadow-root boundaries. Keep related elements in the same tree where possible, or use the component's supported labeling API. Form-associated custom elements and `ElementInternals` provide host-level form and accessibility semantics, while reflected element-reference APIs such as [`ariaLabelledByElements`](https://developer.mozilla.org/en-US/docs/Web/API/Element/ariaLabelledByElements) can support references within their permitted scope. Check browser and assistive-technology support; changing an internal input's ID alone does not fix a cross-root `<label for>` association.

[scroll to top](#accessibility-developer-conventions)

## 2. Tests

Automated checks catch only some accessibility issues. Combine them with keyboard, screen-reader, and visual review; a passing automated test does not establish WCAG conformance.

Calcite Components uses [axe-core](https://github.com/dequelabs/axe-core) through its accessibility test helpers and the `toHaveNoViolations` matcher from [jest-axe](https://github.com/nickcolley/jest-axe), registered with Vitest. `axe-core` detects issues such as invalid ARIA usage and reports uncertain results as "incomplete" for manual review. It detects issues; it does not fix them automatically.

When a new component is added, breaking changes are introduced, and/or as new functionality is added, accessibility tests must take place. **All components should have automated tests pertaining to accessibility.**

### Adding a test

Add accessibility coverage to a component's `<component>.browser.e2e.tsx` file using the browser-mode `accessible` helper:

```ts
import { h } from "@arcgis/lumina";
import { mount } from "@arcgis/lumina-compiler/testing";
import { describe } from "vitest";
import { accessible } from "../../tests/common";

describe("calcite-tree", () => {
  describe("default", () => {
    accessible(() => mount("calcite-tree"));
  });

  describe("with nested children", () => {
    accessible(() =>
      mount(
        <calcite-tree lines>
          <calcite-tree-item>
            <a href="#">Child 2</a>
            <calcite-tree slot="children">
              <calcite-tree-item>
                <a href="https://www.esri.com">Grandchild 1</a>
              </calcite-tree-item>
            </calcite-tree>
          </calcite-tree-item>
        </calcite-tree>
      ),
    );
  });
});
```

The helper creates the `is accessible` test and runs axe-core against the mounted component. Add separate setups for meaningful component states and content.

#### Failed test example

The following abbreviated example is adapted from a historical nested-tree failure. The exact runner output may differ, but the matcher identifies the affected element, rule, and invalid attribute:

```text
FAIL src/components/tree/tree.browser.e2e.tsx
  calcite-tree > with nested children > is accessible

  expect(received).toHaveNoViolations()

  Expected the HTML found at $('calcite-tree[slot="children"]') to have no violations:
  <calcite-tree slot="children" aria-multiselectable="false" ...>

  Received:
  "Elements must only use allowed ARIA attributes (aria-allowed-attr)"

  Fix any of the following:
    ARIA attribute is not allowed: aria-multiselectable="false"
```

Check the element's computed accessibility role and whether that role permits the reported attribute. In this example, a nested tree exposed as a group must not carry a tree-only `aria-multiselectable` attribute. Correct the component's semantics rather than disabling the rule or adding a role only to silence the test. Rerun the focused test and verify the relevant keyboard and screen-reader behavior.

See the [axe `aria-allowed-attr` rule](https://dequeuniversity.com/rules/axe/4.11/aria-allowed-attr) for explanation and remediation guidance.

### How to test

- `pnpm --filter @esri/calcite-components test` runs the component test suites
- `pnpm --filter @esri/calcite-components test:watch:browser` reruns browser tests on file changes
- [Learn more on testing](https://github.com/Esri/calcite-design-system/blob/dev/CONTRIBUTING.md#running-the-tests) from our contributing docs

[scroll to top](#accessibility-developer-conventions)

## 3. Storybook

We've already added the a11y add on, [storybook-addon-a11y](https://storybook.js.org/addons/@storybook/addon-a11y) which uses `axe-core`, the same accessibility engine used for automated testing in CC. As new components and enhancements are added, **ensure stories are updated to test accessibility**. This includes as properties are added to components, to ensure we're upholding high standards to fit our audience's needs.

[Learn more on writing stories](https://github.com/Esri/calcite-design-system/blob/dev/CONTRIBUTING.md#writing-stories) from our contributing docs.

### Adding a new story

To add a story, use the `<component>.stories.ts` file. For example:

```ts
// Accessible example
export const accessibleExample = (): string =>
  html`<button>Accessible button</button>`;

// Inaccessible example due to contrast issues
export const inaccessibleExample = (): string => html`
  <button style="background-color:red;color:darkred">
    Inaccessible button
  </button>
`;
```

Each story will showcase violations (if found), passes, and incomplete checks (requiring a manual check).

For instance, when the `inaccessibleExample` from above is depicted in a story Storybook's accessibility add-on will indicate contrast issues are present. Storybook will identify, but also recommend what is needed to pass the violation. In this example we must ensure there is sufficient contrast between the foreground and background colors to meet WCAG 2.0 AA contrast ratio thresholds of 4.5 to 1.

![Storybook inaccessible example with accessibility contrast issue error depicted](https://user-images.githubusercontent.com/5023024/165529845-bbcbb139-f642-49d4-80a7-e8916e808278.png)

[scroll to top](#accessibility-developer-conventions)
