This list will be updated to include inconsistencies across components. Similar items will be grouped and issues/epics created for 1.0.0.

**epic**: https://github.com/Esri/calcite-design-system/issues/4688 (removal handled by https://github.com/Esri/calcite-design-system/issues/3781)

### Findings

1. **`appearance` prop**: `accordion`, `action`, `button`, `fab`, `color-picker`, `radio-group`, and `chip` all have the prop, but with different union types. [#4744](https://github.com/Esri/calcite-design-system/pull/4744)
    - *Let's try to align the names of the options as much as possible.*
    - *Names should be descriptive and `default` as a value should be avoided.*
1. **`color` prop**: the union types for this prop are also inconsistent across components. [#1220](https://github.com/Esri/calcite-design-system/issues/1220), [#3374](https://github.com/Esri/calcite-design-system/issues/3374)
1. event handlers using `closest` need to take into consideration shadow DOM (https://github.com/Esri/calcite-design-system/issues/3949)
    - *Need a way to automatically catch or test. As a first step, let's go over all event handlers comparing `target`/`currentTarget` with the actual element. 🚧*
1. **`active` vs. `open`**: some components (e.g., `alert`, `dropdown`, `input-x-picker`) use `active`, while others (e.g., `popover`, `tooltip`) use `open` to indicate open state [#4775](https://github.com/Esri/calcite-design-system/pull/4775),[#4972](https://github.com/Esri/calcite-design-system/pull/4972), [#4973](https://github.com/Esri/calcite-design-system/pull/4973), [#5029](https://github.com/Esri/calcite-design-system/pull/5029)
    - *Any open state will use `open` regardless of component visibility*
    - *Any props used to indicate selection should use `selected` instead.*
1. **`heading` vs. `label` vs. `itemTitle`**/**`description` vs. `summary` vs. `itemSubtitle`**: examples include (e.g., `accordion-item`, `block`, `stepper-item`, `list-item`, `tip`. [#4732](https://github.com/Esri/calcite-design-system/pull/4732)
    - *We will use `heading` and `description`*
1. props vs methods for selection state (e.g., `selectedItems` vs `getSelectedItems()`) – **we should favor props to avoid forcing async code on users and to align better w/ native APIs**
1. **`expanded`  vs `open`** - components like `action-bar` , `action-group` uses expanded prop and other component like dropdown uses open to indicate open state.  
    - *expanded is used here as the trigger el and the expanded el is the same.*
1. **`position` vs `placement`** -  components such as `action-bar`, `action-pad`, `shell-panel` use `position` to place the component while others (`input-date-picker`, `dropdown`) use `placement`.
1. Most of the component uses placement prop for positioning `floating-ui` . Should we normalize the `placement` just for `floating-ui` positioning  and use `position` in other places?
    - *🚧*
1. **`position`** prop in tab accepts value `above` and `below`. [#4729](https://github.com/Esri/calcite-design-system/pull/4729)
    - *There is no other component which has this spec and we can replace it with `top | bottom` which aligns with `placement` prop values.*
1. **`iconEnd | iconStart` vs `iconPosition`** - components such as `link`, `button`, `dropdown-item` uses `iconEnd` to specify icon position where as  `accordion` uses `iconPosition` prop. [#4807](https://github.com/Esri/calcite-design-system/pull/4807)
1. **`constant`** prop is being used in `combobox-item`. Could we use something like `disableFilter` which is self explanatory compared to constant.  [#4709](https://github.com/Esri/calcite-design-system/pull/4709)
    - *Prop name should indicate item exclusion from filter*
    - *Proposed name conflicts with context of `filterEnabled`🚧*
1. **`activated` vs `active`** prop - `handle` component uses `activated` prop where as other components such as (`alert`, `dropdown`, `input-x-picker`) uses active to indicate the status of the component.
    - *Prop names should use a concise noun/adjective whenever possible. In this case, `active` is the preferred term.*
1. **`closed`** prop is used in tip-manager component to reflect the closed state of the tool tip. Can we replace it with prop's such as `active` set to `true| false` or use `open` prop and make it a pattern to indicate open state for components such as dropdown, popper, tooltip etc.
    - *It is agreed in discussion that we use `closed` prop for component which are `open` by default*
<<<<<<< HEAD:archive/Consistency-Audit.md
1. `dismissible`, `dismissed` prop is used in `panel`, `notice`, `popover` component where as other components are following pattern of `open` & `close`. [#4789](https://github.com/Esri/calcite-components/pull/4789).
    - These props need to be changed to `closable` and `closed` respectively.
1. `chip` component is lacking `closed` prop which lets the user hide and display the chip. [#4836](https://github.com/Esri/calcite-components/pull/4836)
1. Let user's specify spacing with the help of CSS variables rather than props such as `noPadding`, `disableSpacing` & `disableSpacing` etc.[#4939](https://github.com/Esri/calcite-components/pull/4939)
1. `Accordion` currently doesn't emit any events indicating open / close state. Can we add the spec as other collapsible components such as `action`, `combobox` emits events (`calciteActionMenuOpenChange`) when there is a visible change.
    - *We will add open/close events to components that share that UX 🚧.
    - *Applies to `tree-item` component.
1. Emitting two different events for `Open/close` vs Having one event emitter which indicates change in open status in collapsible components such as `dropdown` , `action-menu` etc. If we are going with one event which indicates the status it is better to have the type defined for EventEmitter and use it across collapsible components(refer to point above).
    - *We will use separate open/close events; this will allow us to introduce `before(Open|Close)` events without confusing dev ergonomics* [6018](https://github.com/Esri/calcite-design-system/issues/6018)
1. combobox component emits `calciteComboboxChange` when there is a change in selection and it contains `selectedItems` as payload unlike dropdown which doesn't emit `selectedItems`. Do we need to parse selectedItems with the Event ? 
    - *look up `selectedItems` prop to get the list of selectedItems)* [#6028](https://github.com/Esri/calcite-design-system/pull/6028)
1. **`date-picker` vs `input-date-picker`** : `date-picker` component emits two different events when there is change for range and non-range values where as `input-date-picker` emits only one events for both range and non-range values.
    - *`date-picker` should use a single event since it's tied to its value (difference is configuration, so dev will know what type they are getting back, no need to differentiate events)*
1. **`date-picker-day`** emits `calciteDateSelect` event when the user clicks on date. This could be a duplicate event considering it emits for every click even when there is no change of date . We can refactor this to `calciteDateChange` and emit only when there is a change in date or we can drop this as external event while `date-picker-month` component emits both change and select events. **@internal**
    - *Supporting components/events should be made internal, we need a clear way to indicate this 🚧*
1. **`modal`**: the current version emits `open` & `close` events after  the animation is finished. While most of the design systems prefer having `willOpen` ,`willClose` events which will be emitted as soon the user initiates it . These events might be helpful in differentiating the time between start  and end of the transition. Applies for `popover` , `alert` & `panel` components .May be worth looking into .
    - *See 19*
1. **`input-date-picker` & `input-time-picker`** currently emits `changeEvent` when the value is changed and the `inputEvent` isn't emitted to indicate that user is interacting with the `input` element of the component.
    - *All input-related components should have corresponding change/input events*
1. **Focus UX** Perform an audit on all components that support keyboard focus and determine where there is misalignment with focus ring styling. https://github.com/Esri/calcite-design-system/issues/4633 https://github.com/Esri/calcite-design-system/issues/3345 
1. **focused** prop: Also decide if places where a `focused` prop is used should use `active` to be consistent with other components.  Currently only `tile` and `radio-button` use `focused` prop, `tile-select` manages a private `focused` state variable.
    - *We will audit these, but should avoid duplicating browser states 🚧*
1. **resultant changes needed to events** - for example - we've changed Chip "dismissible" to "closable" - we should update the event to match. [#6025](https://github.com/Esri/calcite-design-system/pull/6025)
1. **`multi` -> `multiple`** Props names should be abbreviated to make sure it is easy to read and short forms are encouraged when the abbreviated name is long. [#5251](https://github.com/Esri/calcite-design-system/pull/5251)

