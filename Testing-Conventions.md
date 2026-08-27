---
tags: [conventions]
---

Components should have an automated test for any incoming features or bug fixes. Make sure all tests pass as PRs will not be allowed to merge if there is a single test failure.

We encourage writing expressive test cases and code that indicates intent. Use comments sparingly when the aforementioned can't be fully achieved. Keep it clean!

See one of our test examples [here](https://github.com/Esri/calcite-design-system/blob/main/packages/calcite-components/src/components/block/block.e2e.ts).

## Choosing which tests to write

### End-to-end tests

In most cases, when working with components, you will need to write end-to-end tests.

### Unit (spec) tests

If you are adding or updating shared utilities or shared modules you should make sure that there are unit tests covering those use cases.

### Visual regression tests

You don't have to worry about writing visual regression tests. We cover those automatically using [Chromatic](https://www.chromatic.com/) in our build pipeline.

### Writing stories

For each main component (i.e. one that can be used by itself), there should be a `<component-name>.stories.ts` file (following [Component Story Format (CSF)](https://storybook.js.org/docs/html/api/csf)) in its component folder.

The following shows what a minimal stories file should look like (explained below):

```ts
import { modesDarkDefault } from "../../../.storybook/utils";
import { html } from "../../../support/formatting";

export default {
  title: "Components/My Component",
};

export const simple = (): string => html`<my-component></my-component>`;

simple.parameters = {
  args: {
    demoProp: true,
  },
};

export const darkModeRTL = (): string =>
  html`<my-component demo-prop dir="rtl" class="calcite-mode-dark"></my-component>`;

darkModeRTL.parameters = { modes: modesDarkDefault };
```

### Writing Tests

> [!IMPORTANT]
> New tests should be added as browser mode tests instead. [Vitest's browser mode is being prioritized](https://github.com/Esri/calcite-design-system/issues/11268) to help move away from Puppeteer/Node tests. 

### Helpers and utilities

There are helpers and utilities to make testing common workflows easier. 

[`commonTests.ts`](https://github.com/Esri/calcite-design-system/blob/dev/src/packages/components/tests/commonTests/browser/index.ts) contains helpers for common tests that you can import and use for your component. For example, every component should have an [`accessible`](https://github.com/Esri/calcite-design-system/blob/dev/src/tests/commonTests/browser/accessible.ts) test. To use the test in your component, import the helper and assert that the component is accessible.

```ts
import { accessible } from "../../tests/commonTests/browser";

describe("accessible", () => {
  accessible(() => mount(<calcite-example />));
});
```

```ts
import { accessible } from "../../tests/commonTests/browser";

describe("accessible", () => {
  describe("default", () => accessible(() => mount(<calcite-other-example />));

  describe("other mode", () => accessible(() => mount(<calcite-other-example mode="other" />));
});
```

> [!IMPORTANT]
> Each common test should have a parent `describe` block. When using the same helper more than once, wrap each configuration in its own `describe` block. This avoids name clashes because test helpers use fixed names for internal tests and groups.

Here is an example of the helper test usage in [`accordion.e2e.ts`](https://github.com/Esri/calcite-design-system/blob/35f5aaf165b54d3f139e1ff2978a7c0246a0bf69/src/components/accordion/accordion.e2e.ts#L16).

There are many more useful, common tests that you should use in specific scenarios. In most IDEs or text editors, you can search the function name of a common test to find usage examples in component's end-to-end test files.

In addition to the common tests, there are also test utilities in [`utils.ts`](https://github.com/Esri/calcite-design-system/blob/main/packages/calcite-components/src/tests/utils.ts). These utilities are created to avoid duplicate code in component end-to-end test files. If you find yourself creating the same test function for different components, then it should be moved to `utils.ts`. A good example is [`getElementXY`](https://github.com/Esri/calcite-design-system/blob/35f5aaf165b54d3f139e1ff2978a7c0246a0bf69/src/tests/utils.ts#L124-L139). Determining the screen location of an element can be very important when testing interactive components. Here are some end-to-end tests where the utility is used in [`color-picker.e2e.ts`](https://github.com/Esri/calcite-design-system/blob/35f5aaf165b54d3f139e1ff2978a7c0246a0bf69/src/components/color-picker/color-picker.e2e.ts#L232-L236), [`input-e2e.ts`](https://github.com/Esri/calcite-design-system/blob/35f5aaf165b54d3f139e1ff2978a7c0246a0bf69/src/components/input/input.e2e.ts#L289-L293), [`shell-panel.e2e.ts`](https://github.com/Esri/calcite-design-system/blob/35f5aaf165b54d3f139e1ff2978a7c0246a0bf69/src/components/shell-panel/shell-panel.e2e.ts#L381), and [`slider.e2e.ts`](https://github.com/Esri/calcite-design-system/blob/35f5aaf165b54d3f139e1ff2978a7c0246a0bf69/src/components/slider/slider.e2e.ts#L176).

### Prevent unnecessary logging in the build

**This is only necessary if a component's test will produce a lot of console messages in a test run.**

As a best practice when writing tests, prevent emitting console warnings by stubbing them. Depending on the tested component, this may also apply to other console APIs.

Console warnings can end up polluting the build output messaging that makes it more difficult to identify real issues. By stubbing `console.warn`, you can prevent warning messages from displaying in the build. See [`color.e2e`](https://github.com/Esri/calcite-design-system/blob/af0c6cb/src/components/color/color.e2e.ts#L9-L17) for an example.

## Unstable Tests

If you notice that a test fails intermittently during local or CI test runs, it is unstable and must be skipped to avoid holding up test runs, builds and deployments.

To skip a test, use the `skip` method that's available on [tests, or suites](https://jestjs.io/docs/en/api#methods) and submit a pull request. Once that's done, please create a follow-up issue by [choosing](https://github.com/Esri/calcite-design-system/issues/new/choose) the unstable test template and filling it out.

### Determining Coverage

* Make sure the test focuses on the high level fix or feature.
* Existing coverage can be omitted from focused tests.
  * For example, if another test already verifies that an event is emitted, a test focused on a different behavior does not need to assert on that event.
* Unless validating event driven state, use [`vi.waitUntil`](https://vitest.dev/api/vi.html#vi-waituntil) to assert on visual or DOM state. Otherwise, explicitly wait for the relevant event.
* Make sure tests fail when they should so bugs are not missed. Some options:
  1. Write the test first, then implement the fix or feature until the test passes.
  2. Once the test passes, temporarily comment out or revert the fix or feature and verify the test fails.
  3. Copy the test to `dev` and verify it fails there as well.

### Expected code paths

Tests need to be deterministic, so avoid adding code to handle an incomplete state (e.g., handling missing shadow root when querying internal elements). These cases should be strict and fail.

### Internals/Implementation details

Test supported behavior rather than the mechanism implementing it. Internal events, properties, and methods should normally receive coverage through their observable effects. Test them directly only when doing so provides meaningful additional confidence that cannot reasonably be obtained through the public surface.

## Browser mode guidelines

<img alt="status" src="https://img.shields.io/badge/status-draft-yellow?style=for-the-badge">

### Accessing elements for tests

Use the following to determine whether you use a [locator](https://vitest.dev/api/browser/locators) or query the DOM directly in your test:

* use locators when testing user interactions
* use DOM queries when testing the component’s API

> [!NOTE]
> These are general guidelines, not strict rules. Depending on the test, both approaches can still be used. Prefer whatever keeps the test simpler to maintain while remaining stable.

#### Locators

Whenever possible, use one of the semantic [locators provided by Vitest](https://vitest.dev/api/browser/locators) instead of querying by CSS selector with `getBySelector`.

> [!NOTE]
> `getBySelector` is a [custom locator](https://vitest.dev/api/browser/locators.html#custom-locators) added to ease migration of Node E2E tests, which are selector based.
 
### Isolated testing

In certain edge cases, tests might need to run in complete isolation to ensure coverage. For example, a test may need lazy-loading and custom element registration to occur in a clean environment.

These tests should have their own files using the following naming scheme:

```
<component>.<test-case>.isolated.browser.e2e.tsx
```

This ensures the test runs in its own iframe with a clean environment.

### Typing

* Leverage generics in DOM APIs to preserve semantics.
  
    ```ts
    const { el } = await mount(
      <calcite-panel>
        <div id="some-el">Some content</div>
      </calcite-panel>
    );

    const someEl = document.querySelector<HTMLDivElement>("#some-el"); // typed as HTMLDivElement | null
    ```

> [!NOTE]
> TypeScript properly infers the element type when querying by tag.

* Use the [non-null assertion operator](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#non-null-assertion-operator-postfix-) when an element is known to exist, such as elements provided by the test setup and queried directly after mount.

    ```ts
    const { el } = await mount(
      <calcite-panel>
        <div id="some-el">Some content</div>
      </calcite-panel>
    );

    const someEl = el.querySelector<HTMLDivElement>("#some-el")!; // typed as HTMLDivElement
    ```


* Avoid defensive code in tests. It can make deterministic setup issues harder to catch.

    ```ts
    const { el } = await mount(
      <calcite-panel>
        <div id="some-el">Some content</div>
      </calcite-panel>
    );

    const someEl = el.querySelector<HTMLDivElement>("#some-el")!;
    someEl.parentElement!.disabled = true; // contrived example to demonstrate non-null assertion
    ```

### Gotchas

* JSX is based on properties rather than attributes (compared to HTML string templates). Unless a property reflects to an attribute, attribute selectors won’t work. For example, we don’t reflect `value` properties by convention, so while the property will be set in the test setup, it won’t be available to attribute selectors.