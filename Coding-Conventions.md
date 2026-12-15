---
tags: [conventions]
---

This is a living document defining our best practices and reasoning for authoring Calcite Components.

## General Guidelines

Generally adhere to and follow these best practices for authoring components.

- [Google Web Component Best Practices](https://developers.google.com/web/fundamentals/web-components/best-practices)
- [Custom Element Conformance - W3C Editor's Draft](https://w3c.github.io/webcomponents/spec/custom/#custom-element-conformance)
- [Web GIS coding conventions](https://webgis.esri.com/sdk/contributing/coding-conventions) for shared naming, formatting, and commenting guidance
- [Lumina component authoring](https://webgis.esri.com/references/lumina/component) for component structure and runtime APIs

Components use Lit through `@arcgis/lumina`, with TSX rendering compiled by `@arcgis/lumina-compiler`. The sections below retain Calcite-specific conventions and link to shared Web GIS guidance where applicable. Calcite keeps its `calcite` component/event prefixes and existing API names; Web GIS examples using `arcgis` prefixes are not instructions to rename Calcite APIs.

## Component Responsibilities

Calcite Components broadly targets two groups of projects inside Esri:

- **Sites** like [esri.com](https://esri.com) and [developers.arcgis.com](https://developers.arcgis.com).
- **Apps** like [ArcGIS Online](https://arcgis.com), [Vector Tile Style Editor](https://developers.arcgis.com/vector-tile-style-editor), [Workforce](https://www.esri.com/en-us/arcgis/products/workforce/overview), [ArcGIS Hub](https://hub.arcgis.com) etc...

Components should present the minimum possible implementation to be usable by both sites and apps and leave as much as possible to users.

It is generally agreed on that components should not:

- Make network requests. Authentication and the exact environment of the request is difficult to manage and better left to the specific application or site.
- Manage routing or manipulate the URL. Managing the URL is the domain of the specific site or app.
- Implement any feature which can easily be achieved with simple CSS and HTML. E.x. it was decided that `<calcite-switch>` should not support `text` or `position` properties because those could be easily duplicated with CSS ([ref](https://github.com/Esri/calcite-design-system/pull/24#discussion_r289424140))
- Implement any component which might replace a browser feature, without adding functionality that goes above and beyond what browser defaults would provide.

However components are allowed to:

- Use or implement `localStorage` if there is a specific use case.
- Communicate with other components if a specific use case exists.

**Discussed In**:

- [Should tabs support syncing and loading from localstorage](https://github.com/ArcGIS/calcite-components/pull/27) . **Yes** because such feature are difficult to implement for **Sites** and would require lots of additional JavaScript work on the part of teams and authors
- [Should switch support a label](https://github.com/ArcGIS/calcite-components/pull/24#discussion_r289424140). **No** because label place

## Events

Follow the [Lumina events guide](https://webgis.esri.com/references/lumina/events) for event declaration, typing, and documentation.

### Event Names

Event names should be treated like global variables since they can collide with any other event names and global variables. As such follow these guidelines when naming events.

- Name events using `Component + Event name`; for example, a `change` event on `<calcite-tabs>` should be named `calciteTabsChange`.
- Always prefix event names with `calcite` and never use an unprefixed [native DOM event name](https://developer.mozilla.org/en-US/docs/Web/Events).
- For example:
  - Bad: `change`
  - Good: `calciteTabChange`
- If an existing event can be listened to, don't create a new custom event. For example, there is no need to create a `calciteButtonClick` event because a standard `click` event will still be fired from the element.
- For consistency, use `calcite<ComponentName>Change` for value change events.

**Discussed In:**

- <https://github.com/Esri/calcite-design-system/pull/24/files/3446c89010e3ef0421803d68d627aba2e7c4bfa0#r289430227>

### Private/Internal Events

Follow the [internal event guidance](https://webgis.esri.com/references/lumina/events#best-practices-around-emitting-events) for propagation and parent-child communication. Use the `calciteInternal` prefix for Calcite's internal events and follow the [API visibility tags](https://webgis.esri.com/references/api-extractor/tags-reference#special-tags) to control their exposure.

### Event Details

Follow the [event payload guidance](https://webgis.esri.com/references/lumina/events#emitting-events): prefer exposing values as component properties rather than duplicating them in event details. See [typed event listeners](https://webgis.esri.com/references/lumina/events#listening-to-events-on-children-components) for handling native and custom events.

### Native event cancellation

When a component **handles events for its own interaction** (e.g., moving between list items, closing an open menu), if the event is tied to default browser behavior (e.g., space key scrolling the page), `Event.preventDefault()` must be called to avoid mixed behavior.

```tsx
class SomeInputTypeComponent {
  handleKeyDown(event: KeyboardEvent): void {
    if (event.key === "Escape") {
      /* clear text/close popover */
      event.preventDefault(); // let browser or other components know that the event has been handled
    }
    // ...
  }
}
```

For composite components or components that support children (either light or shadow DOM), they may need to check if an event has been canceled (`Event.defaultPrevented`) before handling it.

```tsx
class CompositeOrParentComponent {
  handleKeyDown(event: KeyboardEvent): void {
    if (
      event.key === "Escape" &&
      !event.defaultPrevented // check if child component has already handled this
    ) {
      /* close */
      event.preventDefault(); // let browser or other components know that the event has been handled
    }
    // ...
  }
}
```

### Interaction events

Pointer events should be used in favor of mouse events to maximize device compatibility.

### Event listeners

Follow [Lumina's listener guidance](https://webgis.esri.com/references/lumina/events#listening-to-events) for JSX handlers, listener options, lifecycle-managed listeners, and manual cleanup. Refer to the [List Item implementation](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/components/list-item/list-item.tsx) for Calcite examples.

### Event handling guidelines: Programmatic vs User-initiated actions.

#### User-Initiated Events

Public interaction events communicate state changes caused by user interaction.

Setting a component property or calling a programmatic API must update component state, but should not emit public interaction events unless that API explicitly documents an event contract.

#### Associated state changes

A single user action can cause multiple observable state changes. Emit each public event whose corresponding state changed as part of that action.

Do not emit related events when the action does not change the state represented by that event.

For example, closing the selected tab closes that tab and changes selection. Emit the close event and the tab-selection events. Closing an unselected tab closes that tab but leaves selection unchanged. Emit the close event, but not selection events.

#### Transition events

Transition events that signal the start or completion of an asynchronous component transition may emit for both user-initiated and programmatic changes.

For example, consumers may rely on `before-open`, `open`, `before-close`, and `close` events to coordinate work with an open or close transition.

#### Internal events

Internal events coordinate state between component parts and are not a public event contract. They may emit for both user-initiated and programmatic changes when that synchronization is needed.

For example, `calcite-tab-title` emits `calciteInternalTabsActivate` whenever a tab is activated so `calcite-tab-nav` and related tab components can update their selection. The public `calciteTabsActivate` event emits only when the user activates the tab.

## Properties

Follow [Lumina's property guide](https://webgis.esri.com/references/lumina/properties) for declarations, conversion, and reactivity, and the [API visibility tags](https://webgis.esri.com/references/api-extractor/tags-reference#special-tags) for controlling documentation and type exposure.

### Property values

Property values should be meaningful. Avoid using values such as "default" for default values. Instead, use a more descriptive value.

For instance: `placement: "start" | "end" = "start";` is preferred to `placement: "default" | "end" = "default";`

### Reflecting to attributes

Follow [Lumina's reflected-property guidance](https://webgis.esri.com/references/lumina/properties#reflected-properties). Additionally, favor reflecting properties that:

- Are static or change infrequently (e.g., range limits rather than user-controlled values).
- Represent configuration or state rather than rich data or content (e.g., a mode rather than a placeholder, title, or summary).
- Enable or simplify internal styling.
- Are public and belong to a public component.

Selective reflection gives consumers greater flexibility when querying and styling components and helps preserve component configuration and state when cloning elements. This is particularly important in framework environments where properties may be set instead of attributes.

> [!NOTE]
> Reflected properties with `useDefault: true` do not automatically expose their initial defaults as attributes. See [Default values](#default-values) for styling and querying implications.

### Default values

Declare `useDefault: true` on properties with defined construction-time defaults, regardless of whether they reflect. This includes initialized accessors.

```ts
@property({ reflect: true, useDefault: true })
placement: "start" | "end" = "start";

@property({ useDefault: true })
active = false;
```

Omit `useDefault` when the property has no construction-time default:

```ts
@property({ reflect: true })
href?: string;
```

Values such as `false`, `0`, empty strings, arrays, and objects are defined defaults. `undefined` represents the absence of a value, regardless of whether the property is required.

Do not initialize a property solely to use `useDefault`. Values derived later from content, parent components, controllers, or lifecycle logic are ordinary property updates, not construction-time defaults.

For properties with `useDefault: true`:

- Removing the corresponding observed attribute restores the component-provided default, regardless of whether the property reflects.
- For reflected properties, the initial default does not automatically create an attribute. Subsequent assignments follow normal reflection behavior, including explicit assignments of the default.

> [!NOTE]
> Choose `reflect` independently. It controls property-to-attribute synchronization, not whether observed attributes update properties. `useDefault` does not normalize assigned property values. See [Reflecting to attributes](#reflecting-to-attributes) for reflection guidance.

#### Default-dependent styles

When styling a reflected default, match both the explicit default attribute value and the absence of the attribute:

```scss
:host(:is([placement="start"], :not([placement]))) {
  /* start placement styles */
}
```

Keep explicit non-default selectors unchanged. Retain the explicit default value so the stylesheet's assumption is visible and can be validated against the component source.

Read effective values from component properties rather than assuming corresponding attributes exist.

### Handling property updates

With `useDefault: true` and `reflect: true`, assigning an unchanged default while its corresponding attribute is absent can still register the property in `changes`.

A property appearing in `changes` does not necessarily indicate a value change.

For behavior that requires an actual value change, such as emitting change events or starting transitions, compare the previous and current values. Preserve any required initial-render checks:

```ts
if (
  changes.has("open") &&
  changes.get("open") !== this.open &&
  (this.hasUpdated || this.open !== false)
) {
  this.openHandler();
}
```

Use the previous value recorded in `changes` rather than introducing additional tracking state. Continue using `changes.has()` alone when reflection-only updates are acceptable, such as ordinary recomputation.

This distinction is particularly important for Boolean defaults. Assigning an unchanged `false` leaves the attribute absent, so repeated assignments can continue to request updates.

#### Synchronizing and normalizing properties

Skip unchanged writes when synchronizing or normalizing values to avoid unnecessary lifecycle updates and potential update cycles:

```ts
if (child.open !== this.open) {
  child.open = this.open;
}
```

Compare the current and next values rather than skipping default-valued writes. A parent's default must still replace a child's non-default value.

For one-way Boolean actions, use logical assignment as shorthand for conditional assignment to avoid invoking the setter unnecessarily:

```ts
this.open &&= false; // Close if open.
this.open ||= true; // Open if closed.
```

When synchronizing Boolean properties between components, use an explicit comparison and assignment to propagate changes in both directions (`true` to `false` and vice versa).

## Focus support

Components with focusable content, must implement the following pattern:

```ts
interface FocusableComponent {
  setFocus(options?: FocusOptions): Promise<void>;
}
```

**Note**: Implementations can use the [`focusElement`](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/utils/dom.ts) helper to handle focusing both native and Calcite components.

Examples:

- [`calcite-panel`](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/components/panel/panel.tsx)

## CSS Class Names

Follow [Lumina's styling guide](https://webgis.esri.com/references/lumina/styling#introduction) for shadow-DOM scoping, host selectors, and style composition. Full BEM block names are unnecessary in shadow DOM; Calcite uses short element classes and modifiers, such as `title` and `title--large`.

### CSS lookup object

To enhance maintainability and facilitate easier refactoring, it's beneficial to use a CSS lookup object for storing class names instead of hardcoding them within components.
This approach not only helps prevent errors, such as typos in class names but also simplifies global updates to styling by centralizing class names in one location.
Additionally, it proves useful in testing scenarios involving shadow DOM selectors.

Here’s how you can implement a CSS lookup object:

```tsx
// resources.ts
export const CSS = {
  card: "card",
  title: "title",
  titleLarge: "title--large",
  text: "text",
};
```

Usage in a component:

```tsx
<div class={CSS.card}>
  <h3 class={{ [CSS.title]: true, [CSS.titleLarge]: this.largeTitle }}>
    Title
  </h3>
  <p class={CSS.text}>Text</p>
</div>
```

For dynamic class generation, useful for mutually exclusive classes (e.g., `scale`), the object can also include functions:

```tsx
// resources.ts
export const CSS = {
  card: "card",
  title: "title",
  titleLarge: "title--large",
  text: "text",
  titleScale: (scale: Scale) => `title--scale-${scale}` as const,
};
```

Using dynamic classes:

```tsx
<div class={CSS.card}>
  <h3
    class={{
      [CSS.title]: true,
      [CSS.titleLarge]: this.largeTitle,
      [CSS.titleScale(this.scale)]: true,
    }}
  >
    Title
  </h3>
  <p class={CSS.text}>Text</p>
</div>
```

**Note**: Ensure that class-generating functions are strongly typed to avoid runtime errors.

## Unique IDs for Components

Many times it is necessary for components to have a `id="something"` attribute for things like `<label>` and various `aria-*` properties. To safely generate a unique id for a component but to also allow a user supplied `id` attribute to work follow the following pattern:

```tsx
import { LitElement, h, JsxNode } from "@arcgis/lumina";
import { guid } from "../../utils/guid";

export class Example extends LitElement {
  private fallbackId = `calcite-example-${guid()}`;

  override connectedCallback(): void {
    super.connectedCallback();
    if (!this.id) {
      this.id = this.fallbackId;
    }
  }

  override render(): JsxNode {
    return <slot />;
  }
}
```

This creates an ID such as `calcite-example-51af-0941-54ae-22c14d441beb` while preserving a consumer-supplied `id`. The `guid()` helper uses `Math.random()` and is intended for DOM identifiers, not security-sensitive identifiers. Host attributes are set on the element directly.

## Cleaning up resources

Follow [Lumina's disconnect/reconnect lifecycle guidance](https://webgis.esri.com/references/lumina/lifecycle#disconnectedcallback) for resource cleanup and [listener management](https://webgis.esri.com/references/lumina/events#manual-event-listener-management) for external event targets.

### Timeouts

When using `setTimeout()`, make sure that you clear the timeout using `clearTimeout()` in cases where the same timeout may be called again before the first timeout has finished or if the handler is no longer needed. For example, the handler may no longer need to be called if the component was disconnected from the DOM.

Example:

```tsx
menuFocusTimeout: number;

private focusMenu(): void {
  clearTimeout(this.menuFocusTimeout);
  this.menuFocusTimeout = window.setTimeout(() => focusElement(this.menuEl), 100);
}
```

## Layering

Avoid setting z-index ad hoc and instead use a contextual z-index layer from the [Calcite Tailwind preset](https://github.com/Esri/calcite-design-system/blob/dev/packages/tailwind-preset/src/index.ts). This will ensure proper layering across components.

## Utils

There are utilities for common workflows in [`src/utils`](https://github.com/Esri/calcite-design-system/tree/dev/packages/components/src/utils).

### BigDecimal

`BigDecimal` is a [number util](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/utils/number.ts) that helps with [arbitrary precision arithmetic](https://en.wikipedia.org/wiki/Arbitrary-precision_arithmetic). The util is adopted from a [Stack Overflow answer](https://stackoverflow.com/a/66939244) with some small changes. There are usage examples in [`number.browser.spec.ts`](https://github.com/Esri/calcite-design-system/blob/dev/packages/components/src/utils/number.browser.spec.ts).

### Custom child element support

In order to support certain architectures, parent components might need to handle custom elements that wrap their expected child items within shadow DOM that would prevent discovery when querying the DOM.

For such cases, the following pattern will enable developers to create custom child/item components and have them work seamlessly with parent components.

#### Parent component

- Must provide a `customItemSelectors` property to allow querying for custom elements in addition to their expected children.
- Extract the required child APIs into a shared type in the parent's type module. Lumina component classes extend `HTMLElement`, so they can be used directly as element types.

##### Example

###### `parent/types.ts`

```ts
import type { Child } from "../child/child";

export type ChildComponentLike = Pick<
  Child,
  "required" | "props" | "from" | "parent"
>;
export type ChildComponentLikeElement = ChildComponentLike & HTMLElement;
```

###### `parent/parent.tsx`

```tsx
  @property() selectedItem?: Child | ChildComponentLikeElement;
```

###### `custom-item/custom-item.tsx`

```tsx
export class CustomItem extends LitElement implements ChildComponentLike {
  private childComponentRef = createRef<Child>();

  @property({ useDefault: true }) required = false;
  @property({ useDefault: true }) props = "";
  @property({ type: Number, useDefault: true }) from = 0;

  @method() async parent(): Promise<string> {
    return this.childComponentRef.value!.parent();
  }

  override render(): JsxNode {
    return (
      <calcite-child
        required={this.required}
        props={this.props}
        from={this.from}
        ref={this.childComponentRef}
      />
    );
  }
}
```

#### Custom child component

- Must implement the element interface expected by the parent (e.g., `ChildComponentLike`).

#### Notes

- This pattern should be applied sparingly and on a case-by-case basis.
- We can refine this pattern as we go on, but additional modifications needed to handle the custom items workflow will be considered out-of-scope and thus not supported.
- Until we have documentation covering creating custom elements, `customItemSelectors` must be made internal and any `ChildComponentLike` types must be excluded from the doc.
- Please refer to <https://github.com/Esri/calcite-design-system/pull/7608/> as an example on how this pattern is applied.

## Shadow DOM slot projection and child discovery

Some Calcite components manage child components that may be provided by consumers through slots. When a component supports this composition pattern, avoid relying on `querySelector()` or `querySelectorAll()` from the host component to discover managed children.

Use slot-assignment APIs and composed-tree-aware state instead.

### Why

`querySelector()` and `querySelectorAll()` only search DOM descendants in the tree where the query runs. They do not represent the composed tree seen by users when elements are projected through Shadow DOM slots.

This breaks when a wrapper component renders a Calcite parent component in its shadow root and lets consumers provide child components through a slot.

```html
<wrapper-host>
  <calcite-action icon="plus" text="Add"></calcite-action>
  <calcite-action icon="trash" text="Delete"></calcite-action>
</wrapper-host>

<script type="module">
  customElements.define(
    "wrapper-host",
    class extends HTMLElement {
      constructor() {
        super();

        const root = this.attachShadow({ mode: "open" });

        root.innerHTML = `
          <calcite-action-bar>
            <slot></slot>
          </calcite-action-bar>
        `;
      }
    },
  );
</script>
```

In this example, the `calcite-action`s are rendered as part of the action bar's composed content, but they are not DOM descendants of `calcite-action-bar`. Code like this will miss them:

```ts
const actions = Array.from(this.querySelectorAll("calcite-action"));
```

When this happens, component state can drift from the rendered structure. For action components, this can affect overflow behavior, keyboard navigation, selection state, action text visibility, group state, and menu behavior.

### When to replace query-based discovery

Replace host-based `querySelector()`/`querySelectorAll()` child discovery when all of the following are true:

- The component owns behavior for specific child components.
- Those child components can be provided through a slot.
- The component behavior should support children projected from another component's Shadow DOM.
- The queried result affects state, interaction, accessibility, overflow, or rendering.

This pattern is especially relevant for parent-child component APIs such as `action-bar`/`action-group`/`action` where consumers may slot child components into an internally rendered parent.

Do not replace query-based discovery when the query is intentionally scoped to the component's own shadow DOM implementation details, or when the component contract intentionally excludes projected children.

### Preferred pattern

Use the component's slot as the source of truth for assigned children.

```tsx
private defaultSlotRef = createRef<HTMLSlotElement>();

private handleDefaultSlotChange(): void {
  this.syncActionsAndEmitChange();
}

render(): JsxNode {
  return <slot onSlotChange={this.handleDefaultSlotChange} ref={this.defaultSlotRef} />;
}
```

Then derive child state from the assigned elements.

```ts
private syncActions(): void {
  const actions = this.defaultSlotRef.value
    ? getSlotAssignedElements<Action["el"]>(this.defaultSlotRef.value, "calcite-action")
    : [];

  this._actions = actions;
  this.syncSelectionState();
}
```

Prefer shared slot helpers such as `getSlotAssignedElements()` or `slotChangeGetAssignedElements()` so slot handling stays consistent.

```ts
export function getSlotAssignedElements<T extends Element>(
  slot: HTMLSlotElement,
  selector?: string,
): T[] {
  const assignedElements = slot.assignedElements({
    flatten: true,
  });

  return selector
    ? filterElementsBySelector<T>(assignedElements, selector)
    : (assignedElements as T[]);
}
```

Use `flatten: true` so fallback slot assignments are resolved where appropriate.

### Child container updates

`slotchange` only reports changes for the slot where it fires. A parent slot can discover direct assigned elements, but it cannot observe every nested slot inside child components.

For nested component structures, let each child container track its own slot and notify the owning parent with an internal event.

`calcite-action-group` tracks its assigned actions, then emits an internal change event.

```ts
private syncActions(): void {
  const actions = this.defaultSlotRef.value
    ? getSlotAssignedElements<Action["el"]>(this.defaultSlotRef.value, "calcite-action")
    : [];

  this._actions = actions;
  this.syncSelectionState();
}

private syncActionsAndEmitChange(): void {
  this.syncActions();
  this.calciteInternalActionGroupActionsChange.emit();
}

private handleDefaultSlotChange(): void {
  this.syncActionsAndEmitChange();
}
```

The owning component should listen for that internal event and resync its derived state only when the event comes from a tracked child.

```ts
private handleActionGroupActionsChange(event: CustomEvent<void>): void {
  const group = event.target as ActionGroup["el"];

  if (!this.getTrackedActionGroups().includes(group)) {
    return;
  }

  this.syncActionsAndOverflow();
}
```

This keeps the data model aligned with the composed structure without requiring the parent to query through another component's shadow or light DOM implementation.
