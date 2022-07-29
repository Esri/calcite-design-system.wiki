This list will be updated to include inconsistencies across components. Similar items will be grouped and issues/epics created for 1.0.0.

- **epic**: https://github.com/Esri/calcite-components/issues/4688 (removal handled by https://github.com/Esri/calcite-components/issues/3781)
- **`appearance` prop**: `accordion`, `action`, `button`, `fab`, `color-picker`, `radio-group`, and `chip` all have the prop, but with different union types. Lets try to align the names of the options as much as possible.
- **`color` prop**: the union types for this prop are also inconsistent across components. [#1220](https://github.com/Esri/calcite-components/issues/1220), [#3374](https://github.com/Esri/calcite-components/issues/3374)
- event handlers using `closest` need to take into consideration shadow DOM (https://github.com/Esri/calcite-components/issues/3949)
- **`active` vs. `open`**: some components (e.g., `alert`, `dropdown`, `input-x-picker`) use `active`, while others (e.g., `popover`, `tooltip`) use `open` to indicate open state 
- **`heading` vs. `label` vs. `itemTitle`**/**`description` vs. `summary` vs. `itemSubtitle`**: examples include (e.g., `accordion-item`, `block`, `stepper-item`, `list-item`, `tip`.
- props vs methods for selection state (e.g., `selectedItems` vs `getSelectedItems()`) – **we should favor props to avoid forcing async code on users and to align better w/ native APIs**
- **`expanded`  vs `open`** - components like `action-bar` , `action-group` uses expanded prop and other component like dropdown, alert uses open to indicate open state. 
- **`position` vs `placement`** -  components such as `action-bar`, `action-pad`, `shell-panel` use `position` to place the component while others (`input-date-picker`, `dropdown`) use `placement`.
- Most of the component uses placement prop for positioning popper . Should we normalize the `placement` just for `popper` positioning  and use `position` in other places?
- **`position`** prop in tab accepts value `above` and `below`. There is no other component which has this spec and we can replace it with `top | bottom` which aligns with `placement` prop values. 
- **`iconEnd | iconStart` vs `iconPosition`** - components such as `link`, `button`, `dropdown-item` uses `iconEnd` to specify icon position where as  `accordion` uses `iconPosition` prop. 
- **`constant`** prop is being used in `combo-box-item`. Could we use something like `disableFilter` which is self explanatory compared to constant. 
- **`activated` vs `active`** prop - `handle` component uses `activated` prop where as other components such as (`alert`, `dropdown`, `input-x-picker`) uses active to indicate the status of the component. 
- **`closed`** prop is used in tip-manager component to reflect the closed state of the tool tip. Can we replace it with prop's such as `active` set to `true| false ` or use `open` prop and make it a pattern to indicate open state for components such as dropdown, popper, tooltip etc.
-  `Accordion` currently doesn’t emit any events indicating open / close state. Can we add the spec as other collapsable components such as `action`, `combobox` emits events (`calciteActionMenuOpenChange`) when there is a visible change. 
- Emitting two different events for `Open/close` vs Having one event emitter which indicates change in open status in collapsable components such as `dropdown` , `action-menu` etc. If we are going with one event which indicates the status it is better to have the type defined for EventEmitter and use it across collapsable components(refer to point above).
- combobox component emits `calciteComboboxChange` when there is a change in selection and it contains `selectedItems` as payload unlike dropdown which doesn't emit `selectedItems`. Do we need to parse selectedItems with the Event ? ( devs can always look up `selectedItems` prop to get the list of selectedItems)
- **`date-picker` vs `input-date-picker`** : `date-picker` component emits two different events when there is change for range and non-range values where as `input-date-picker` emits only one events for both range and non-range values.
- **`date-picker-day`** emits `calciteDateSelect` event when the user clicks on date. This could be a duplicate event considering it emits for every click even when there is no change of date . We can refactor this to `calciteDateChange` and emit only when there is a change in date or we can drop this as external event while `date-picker-month` component emits both change and select events. **@internal**
- **`modal`**: the current version emits `open` & `close` events after  the animation is finished. While most of the design systems prefer having `willOpen` ,`willClose` events which will be emitted as soon the user initiates it . These events might be helpful in differentiating the time between start  and end of the transition. Applies for `popover` , `alert` & `panel` components .May be worth looking into .
- **`input-date-picker` & `input-time-picker`** currently emits `changeEvent` when the value is changed and the `inputEvent` isn't emitted to indicate that user is interacting with the `input` element of the component.
- **Focus UX** Perform an audit on all components that support keyboard focus and determine where there is misalignment with focus ring styling.
- **focused** prop: Also decide if places where a `focused` prop is used should use `active` to be consistent with other components.  Currently only `tile` and `radio-button` use `focused` prop, `tile-select` manages a private `focused` state variable.
- **resultant changes needed to events** - for example - we've changed Chip "dismissible" to "closable" - we should update the event to match.


