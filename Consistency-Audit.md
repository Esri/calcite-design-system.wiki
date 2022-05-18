This list will be updated to include inconsistencies across components. Similar items will be grouped and issues/epics created for 1.0.0.

- **epic**: https://github.com/Esri/calcite-components/issues/3781
- **`appearance` prop**: `accordion`, `action`, `button`, `fab`, `color-picker`, `radio-group`, and `chip` all have the prop, but with different union types. Lets try to align the names of the options as much as possible.
- **`color` prop**: the union types for this prop are also inconsistent across components. [#1220](https://github.com/Esri/calcite-components/issues/1220), [#3374](https://github.com/Esri/calcite-components/issues/3374)
- event handlers using `closest` need to take into consideration shadow DOM (https://github.com/Esri/calcite-components/issues/3949)
- **`active` vs. `open`**: some components (e.g., `alert`, `dropdown`, `input-x-picker`) use `active`, while others (e.g., `popover`, `tooltip`) use `open` to indicate open state 
- **`heading` vs. `label` vs. `itemTitle`**/**`description` vs. `summary` vs. `itemSubtitle`**: examples include (e.g., `accordion-item`, `block`, `stepper-item`, `list-item`, `tip`.
- props vs methods for selection state (e.g., `selectedItems` vs `getSelectedItems()`) – **we should favor props to avoid forcing async code on users and to align better w/ native APIs**
- **`expanded`  vs `open`** - components like `action-bar` , `action-group` uses expanded prop and other component like dropdown, alert uses open to indicate open stat. 
- **`menuOpen` vs `open`** - `action-group` component uses `menuOpen` prop where as `action-menu` uses `open` prop .
- **`position` vs `placement`** -  components such as `action-bar`, `action-pad`, `shell-panel` use `position` to place the component like while others (`input-date-picker`, `dropdown` etc.) use `placement`.
- Most of the component uses placement prop for positioning popper . Should we normalize the `placement` just for `popper` positioning  and use `position` in other places?
- **`position`** prop in tab accepts value `above` and `below`. There is no other component which has this spec and we can replace it with `top | bottom` which aligns with `placement` prop values. 
- **`iconEnd | iconStart` vs `iconPosition`** - components such as `link`, `button`, `dropdown-item` uses `iconEnd` to specify icon position where as  `accordion` uses `iconPosition` prop. 

