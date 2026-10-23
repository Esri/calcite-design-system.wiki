---
tags: [conventions]
---

Components should have an automated test for any incoming features or bug fixes. Make sure all tests pass as PRs will not be allowed to merge if there is a single test failure.

We encourage writing expressive test cases and code that indicates intent. Use comments sparingly when the aforementioned can't be fully achieved. Keep it clean!

See one of our test examples [here](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/components/block/block.browser.e2e.tsx).

## Choosing which tests to write

### End-to-end tests

In most cases, when working with components, you will need to write end-to-end tests.

### Unit (spec) tests

If you are adding or updating shared utilities or shared modules you should make sure that there are unit tests covering those use cases.

### Visual regression tests

You don't have to write visual regression tests. [Chromatic](https://www.chromatic.com/) runs visual snapshots when the `pr ready for visual snapshots` label is applied to a pull request.

### Writing stories

For each main component (i.e. one that can be used by itself), there should be a `<component-name>.stories.ts` file (following [Component Story Format (CSF)](https://storybook.js.org/docs/html/api/csf)) in its component folder.

The following shows what a minimal stories file should look like (explained below):

```ts
import { boolean, modesDarkDefault } from "../../../.storybook/utils";
import { html } from "../../../support/formatting";
import "./my-component";

export default {
  title: "Components/My Component",
  args: { demoProp: true },
  argTypes: { demoProp: { control: "boolean" } },
};

export const simple = (args: { demoProp: boolean }): string =>
  html`<my-component ${boolean("demo-prop", args.demoProp)}></my-component>`;

export const darkModeRTL = (): string =>
  html`<my-component
    demo-prop
    dir="rtl"
    class="calcite-mode-dark"
  ></my-component>`;

darkModeRTL.parameters = { modes: modesDarkDefault };
```

### Writing Tests

> [!IMPORTANT]
> New tests should be added as browser mode tests instead. [Vitest's browser mode is being prioritized](https://github.com/Esri/calcite-design-system/issues/11268) to help move away from Puppeteer/Node tests.

### Helpers and utilities

There are helpers and utilities to make testing common workflows easier.

[`tests/common`](https://github.com/Esri/calcite-design-system/tree/dev/packages/components/src/tests/common) contains helpers for common tests. Every component should have an [`accessible`](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/tests/common/accessible.ts) test. Add JSX examples to a `.browser.e2e.tsx` file:

```tsx
import { h } from "@arcgis/lumina";
import { mount } from "@arcgis/lumina-compiler/testing";
import { describe } from "vitest";
import { accessible } from "../../tests/common";

describe("accessible", () => {
  accessible(() => mount(<calcite-example />));
});
```

```tsx
describe("accessible", () => {
  describe("default", () => accessible(() => mount(<calcite-other-example />)));

  describe("other mode", () =>
    accessible(() => mount(<calcite-other-example mode="other" />)));
});
```

> [!IMPORTANT]
> Each common test should have a parent `describe` block. When using the same helper more than once, wrap each configuration in its own `describe` block. This avoids name clashes because test helpers use fixed names for internal tests and groups.

Here is an example of the helper test usage in [`accordion.browser.e2e.tsx`](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/components/accordion/accordion.browser.e2e.tsx).

There are many more useful, common tests that you should use in specific scenarios. In most IDEs or text editors, you can search the function name of a common test to find usage examples in component's end-to-end test files.

There are also test utilities in [`tests/utils`](https://github.com/Esri/calcite-design-system/tree/dev/packages/components/src/tests/utils). Reuse these instead of duplicating setup or assertions. Puppeteer utilities are for existing Node E2E tests; new browser-mode tests should use DOM APIs and Vitest browser locators.

### Prevent unnecessary logging in the build

**This is only necessary if a component's test will produce a lot of console messages in a test run.**

As a best practice when writing tests, prevent emitting console warnings by stubbing them. Depending on the tested component, this may also apply to other console APIs.

Console warnings can pollute build output and make real issues more difficult to identify. Use the [`mockConsole`](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/tests/utils/logging.ts) test utility to suppress the expected console methods for a suite.

## Unstable Tests

If you notice that a test fails intermittently during local or CI test runs, it is unstable and must be skipped to avoid holding up test runs, builds and deployments.

To skip a test, use the `skip` method that's available on [tests or suites](https://vitest.dev/api/#test-skip) and submit a pull request. Once that's done, please create a follow-up issue by [choosing](https://github.com/Esri/calcite-design-system/issues/new/choose) the unstable test template and filling it out.

### Determining Coverage

- Make sure the test focuses on the high level fix or feature.
- Existing coverage can be omitted from focused tests.
  - For example, if another test already verifies that an event is emitted, a test focused on a different behavior does not need to assert on that event.
- Use retrying assertions such as `expect.element(locator)` or `expect.poll()` for visual or DOM state. Use `vi.waitUntil()` to wait for a truthy condition, not an assertion callback that returns `undefined`. For event-driven state, explicitly wait for the relevant event.
- Make sure tests fail when they should so bugs are not missed. Some options:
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

- use locators when testing user interactions
- use DOM queries when testing the component’s API

> [!NOTE]
> These are general guidelines, not strict rules. Depending on the test, both approaches can still be used. Prefer whatever keeps the test simpler to maintain while remaining stable.

#### Locators

Whenever possible, use one of the semantic [locators provided by Vitest](https://vitest.dev/api/browser/locators) instead of querying by CSS selector with `getBySelector`.

> [!NOTE] > `getBySelector` is a [custom locator](https://vitest.dev/api/browser/locators.html#custom-locators) added to ease migration of Node E2E tests, which are selector based.

### Isolated testing

In certain edge cases, tests might need to run in complete isolation to ensure coverage. For example, a test may need lazy-loading and custom element registration to occur in a clean environment.

These tests should have their own files using the following naming scheme:

```text
<component>.<test-case>.isolated.browser.e2e.tsx
```

This ensures the test runs in its own iframe with a clean environment.

### Typing

- Leverage generics in DOM APIs to preserve semantics.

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

- Use the [non-null assertion operator](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#non-null-assertion-operator-postfix-) when an element is known to exist, such as elements provided by the test setup and queried directly after mount.

  ```ts
  const { el } = await mount(
    <calcite-panel>
      <div id="some-el">Some content</div>
    </calcite-panel>
  );

  const someEl = el.querySelector<HTMLDivElement>("#some-el")!; // typed as HTMLDivElement
  ```

- Avoid defensive code in tests. It can make deterministic setup issues harder to catch.

  ```ts
  const { el } = await mount(
    <calcite-panel>
      <div id="some-el">Some content</div>
    </calcite-panel>
  );

  const someEl = el.querySelector<HTMLDivElement>("#some-el")!;
  el.disabled = true;
  ```

### Gotchas

- JSX is based on properties rather than attributes (compared to HTML string templates). Unless a property reflects to an attribute, attribute selectors won’t work. For example, we don’t reflect `value` properties by convention, so while the property will be set in the test setup, it won’t be available to attribute selectors.
