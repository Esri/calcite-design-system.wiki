---
tags: [documentation, conventions]
---

## Required JSDoc

Some JSDoc tags are required for all forms of API, to ensure accuracy and consistency for generated documentation. The following are required:

### @public and @internal

Use `@public` to expose API in public types and public documentation. If it is not present, API will not be publicly exposed.

Use `@internal` for APIs that should:

- Remain in type output
- Appear in internal docs
- Not appear in public docs

### @since

Use to declare the version the API was introduced. Only required for public APIs.

```tsx
/**
 * Year of birth of the user.
 * @public
 * @since 4.32
 */
@property() yearOfBirth?: number;
```

With `@copyDoc`
```tsx
/**
 * @copyDoc
 * @public
 * @since 4.32
 */
@property() yearOfBirth?: number;
```

### @docGroup and @parent

To support automated linking and grouping of components on the documentation site, the following tags are should be used when applicable:

- `@docGroup`: provide an arbitrary string to group the component by in the documentation site navigation tree. Use the same string to add components to the same group. Capitalization and spaces will appear as-is.
- `@parent`: provide the parent element name (eg. `calcite-autocomplete`). Creates a link to the component's parent documentation site page.

## Style guide

Follow these conventions when adding or editing API reference:

- Use complete sentences with proper grammar, capitalization, and punctuation.
- No abbreviations, e.g. use "property" instead of "prop".
- Verbs must be in present tense.
- Use the full tag name when referencing other Calcite Components (prefix with `calcite-`), e.g. `calcite-button` instead of `button`.
- For plural context, use `calcite-button`s instead of `calcite-button` elements.
- Use backticks (`` ` ``) for the names of slots, events, properties, CSS variables, and component names (e.g. `calcite-button` instead of calcite-button and `selectionMode` instead of "selectionMode"). Also use backticks for the values of properties and event details (e.g. `true`). If the value is a string, use both backticks and double quotes (e.g. `"single-persist"`).
- Only use single quotes (`'`) as apostrophes.
- No links or URLs allowed in descriptions. If a link is necessary, a custom JSDoc tag should be added and parsed in the SDK site.
- Refrain from using "e.g." or "i.e." references. Leverage "such as" (or similar) where examples are referenced.
- For boolean attributes, use "When `true`, xxx" or "When `false`, xxx" to communicate behavior in the different states.
- Use "Accessible" instead of "Aria" or "a11y" language.
- Verify slots and properties/attributes don't use the text "optional" in their descriptions.
- For CSS token properties, avoid the use of forward slashes (`/`) in descriptions as it causes the generated API documentation to be cut off.

### Shared definitions using `@copyDoc`

Descriptions that are shared across components should use the `@copyDoc` tag to improve consistency and reduce repetition in the repository.

#### Support

- `@copyDoc` support includes:
  - Sections: `properties`, `methods`, and `events`
  - Fields: `deprecated`, `description`, `docTags`, `readonly`, and `return`
- Unsupported in `@copyDoc`:
  - Sections: `slots`

#### Usage

To add shared component documentation definitions, perform the following:

- Add a shared definition in the [api-extractor.config.ts file](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/api-extractor.config.ts) within the `copyDocDefinitions` object. The `copyDocDefinitions` object stores shared documentation definitions by section, such as `properties`, `methods`, and `events`. For example with the `properties` section:
  ```ts
  copyDocDefinitions: {
    properties: {
      checked: {
        description: "When `true`, the component is checked.",
      },
    ...
  ```
- Use the `@copyDoc` tag in the component file in place of the description. If a matching section and name exists in `copyDocDefinitions`, in this case `properties` and `checked`, then the documentation will use the associated description. In the example below, the description would read "When `true`, the component is checked."

  ```tsx
  /** @copyDoc */
  @property({ reflect: true }) checked = false;
  ```

  - Other tags, such as `@deprecated` or `@required`, can be used in conjunction with `@copyDoc`, such as with the example below.

    ```tsx
    /**
     * @copyDoc
     * @deprecated in v5.1.0, removal target v6.0.0 - This property has no effect on the component.
     */
    ```

In some cases a component may need different verbiage than the default description in `@copyDoc`. For example, most `heading` properties use the verbiage "Specifies the component's heading text." List Item Group uses the more specific description "Specifies the heading text for the nested `calcite-list-item` rows."
To facilitate using a component-specific description either:

- Use override functions, such as the [`heading` property in api-extractor.config.ts](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/api-extractor.config.ts). Name each override function after the target `property`, `method`, or `event` section. Override functions give access to API metadata which can be used to customize `@copyDoc` definitions.
  - In the override function example below, the `heading` property uses `apiClass.name` to return a specific value for List Item Group.

  ```ts
  copyDocDefinitions: {
    properties: {
      heading(_apiProperty, apiClass) {
        const descriptionOverrides: Record<string, string> = {
          ListItemGroup: "Specifies the heading text for the nested `calcite-list-item` rows.",
        };

        return {
          description: descriptionOverrides[apiClass.name] ?? "Specifies the component's heading text.",
        };
      },
  ...
  ```

  - Add the `@copyDoc` tag in the component `.tsx` file.

  ```tsx
  /** @copyDoc */
  @property({ reflect: true }) heading?: string;
  ```

- Add a description directly in the component file instead of using `@copyDoc`. When a matching `@copyDoc` definition exists, you can choose not to use it and provide a separate description in the component’s .tsx file instead. For instance:
  ```tsx
  /** Specifies the heading text for the nested `calcite-list-item` rows. */
  @property({ reflect: true }) heading?: string;
  ```

For additional guidance, review the [Web GIS Resources `@copyDoc` documentation](https://webgis.esri.com/references/api-extractor/tags-reference#copydoc).

## Slots

To document slots for a component, declare a type-only property on the component:

```tsx
//#region Type-only metadata members

override ["@slots"]!: ComponentSlots;

//#endregion
```

Then, add an associated interface that defines the slot/s along with their descriptions and metadata, following the `<ComponentName>Slots` naming convention:

```tsx
interface ComponentSlots {
  /**
   * Default slot
   * @public
   * @since 5.2.0
   */
  "": Node[];
  /** 
   * Example description
   * @public
   * @deprecated in v4.0.0, removal target v6.0.0 - Use the `iconStart` property instead.
   */
  "icon-start": Icon;
}
```

- The "default" slot name is an empty string: `""`
- The types are not used for type checking, only for documentation
- If the component permits slotting any kind of element, use the `Node[]` type. If it only permits slotting a single element, or some specific element, use a more specific type (like `Icon[]` or `HTMLButtonElement`).

## Storybook

Calcite Components uses [Storybook](https://storybook.js.org/) to provide an interactive showcase of components with accompanying documentation and also to provide previews for screenshot testing. Storybook is deployed with prerelease versions, whereas the [SDK site](https://developers.arcgis.com/calcite-design-system/components/) is only updated during releases. Storybook is a great resource for testing the newest changes and viewing the newest API reference.

### Writing stories

For each main component (i.e. one that can be used by itself), there should be a `<component-name>.stories.ts` file in its component folder.

Each component should use the [Component Story Format (CSF)](https://storybook.js.org/docs/html/api/csf) with at least two stories. If your component has properties that effect visual styles, you can use the [storybook knobs addon](https://www.npmjs.com/package/@storybook/addon-knobs) to allow people to manipulate properties and see live updates in the documentation. A minimal stories file might look something like this (explained below):

```ts
import { boolean } from "@storybook/addon-knobs";
import { modesDarkDefault } from "../../../.storybook/utils";
import { storyFilters } from "../../../.storybook/helpers";
import { html } from "../../../support/formatting";
import notes from "./readme.md";

export default {
  title: "Components/My Component",
  parameters: { notes },
  ...storyFilters(),
};

export const simple = (): string =>
  html`<my-component demo-prop="${boolean("demo-prop", true)}"></my-component>`;

export const darkModeRTL_TestOnly = (): string =>
  html`<my-component
    demo-prop
    dir="rtl"
    class="calcite-mode-dark"
  ></my-component>`;

darkModeRTL_TestOnly.parameters = { modes: modesDarkDefault };
```

Make sure to import the README generated by Stencil so that it can be viewed in Storybook. Parent components should also import the READMEs for their children:

```ts
import accordionReadme from "./readme.md";
import accordionItemReadme from "../accordion-item/readme.md";

export default {
  title: "Components/Accordion",
  parameters: {
    notes: {
      accordion: accordionReadme,
      accordionItem: accordionItemReadme
    },
    ...
};
```

#### General guidelines

- Story names should be camelCased
- All stories need to import the `storyFilters` util and include it in the default export so stories can be properly filtered
- Update the [main custom theme](https://github.com/Esri/calcite-design-system/blob/main/packages/calcite-components/src/05-custom-theme.stories.mdx) story instead of adding a specific story showing how to use a custom CSS prop
- Should only have HTML for the component or use case itself (e.g., no need to wrap in calcite-label)
- Update the `simple` story with a corresponding knob instead of adding a story specific to a new prop
- Don't add or update a story if it is covered by an existing one

#### Interactive showcase stories

- Should have knobs configured to allow users to toggle different options available to the component
- The simplest, base configuration should be named `simple` for consistency
- This story should have as many knobs possible for developers to interact with
- Should have one story per unique, supported use case
- Stories that can be covered by adding a new prop/knob should instead update an existing playground story (with the exception of `_TestOnly` stories, explained below)

#### Screenshot test-only stories

- Should have the minimal HTML needed to reproduce the test scenario
- Should not have knobs since screenshot tests cannot interact with them
- Stories that are only meant for testing should use the `_TestOnly` suffix, which ensures it is only used for the screenshot test build. For example, if a snapshot with specific properties is needed for testing, it wouldn't need to be included in the playground where knobs can be used to display the state in the `simple` story.
- Stories that are not meant for testing should use the `_NoTest` suffix, which ensures it is only used for the internal playground build. For example, stories that requires interaction not supported by the screenshot test environment, such as changing knobs.
- The `simple` story and any other significant configuration should have a matching `darkModeRTL_TestOnly` story
  - In order to reduce snapshot count, dark mode and RTL visual tests have been combined

### Using utilities

There are a variety of Storybook [helpers](https://github.com/Esri/calcite-design-system/blob/main/packages/calcite-components/.storybook/helpers.ts) and [utilities](https://github.com/Esri/calcite-design-system/blob/main/packages/calcite-components/.storybook/utils.tsx) that should be used for common patterns. You can use existing stories as a reference for when/how the utilities and helpers should be used.
