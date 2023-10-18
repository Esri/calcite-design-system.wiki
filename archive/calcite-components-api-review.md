## General

1. when to use `enable-`/`disable` vs using a concise word (e.g., `collapsible` vs. `disable-expand`)?
2. `value` type - some components could allow types besides string for flexibility
3. are purely stylistic props internal? E.g., `hovered`
4. `calciteComponentOpen` and `calciteComponentClose` vs `calciteComponentToggle`? Currently, most have open/close events.
5. name for a11y-required label, some components use `label` or `<something>-label` to ensure component is accessible, others use it differently (e.g. `option` uses it to render the option's display text)
6. `setFocus` on all components? this can be done post v1.0.0
7. has outdated doc: custom attr/native attr/slots/events sections -> props should be used instead; slots should be doc'd via JSDoc; adding proper props helps keep types in check and can leverage the built-in doc generation features
8. using more general events (either abstract or parent component)? e.g. pick-list-item & value-list-item use `calciteListItemChange` instead of having component-specific ones
9. each approved item should be added to conventions doc
10. `title` vs `heading`, `subtitle` vs `summary`/`description`
11. when do we use `<component>Change`?
12. passing slot content instead on adding 1-off props
13. register/unregister events internal
14. if all component focus/blur events will be the same, introduce add calcite-level focus events
15. avoid emitting during initialization (e.g., initial value of a component should not emit "change")
16. for components with two modes, should the component use `mode-or-similar-name=default|mode` or just add `mode` and wait for need?
    some props do this already (e.g., `color` appearance=default|embedded)
17. all public events should have doc
18. ensure dialog-like components have consistent APIs to open/close (props or methods?) and corresponding events

## Notes

* Some of these entries not be applicable after some PRs land (e.g., component split up)
* Each addressed item should have any associated convention added to `conventions/readme.md`

## Pending

- [ ] prop types
- [ ] ensure documented props are public (some are internal)

## calcite-accordion-item

### Props

* `item-subtitle` -> `summary` [10]
* `item-title` -> `heading` [10]

### Events

* `calciteAccordionItemClose` -> drop; doesn't seem to be emitted
* `calciteAccordionItemKeyEvent` -> internal
* `calciteAccordionItemRegister` -> internal
* `calciteAccordionItemSelect` [17]

## calcite-accordion

N/A

## calcite-action-bar

N/A

## calcite-action-group

N/A

## calcite-action-pad

N/A

## calcite-action

### Props

* `indicator` -> `unread`, `notification`, `updated`

## calcite-alert

[18]

### Events

* `calciteAlertClose` & `calciteAlertOpen` [4]

### Slots

* `alert-link` -> `link`
* `alert-message` -> `message`
* `alert-title` -> `title`

## calcite-avatar

### Props

* `thumbnail` -> `thumbnail-url`

## calcite-block-section

N/A

## calcite-block

### Props

* `drag-handle` -> internal?; `handled`, `handle-enabled` [1]

## calcite-button

### Props

* `href` -> does this overlap w/ `calcite-link`?
* `split-child` -> internal? aside: has knowledge of calcite-split-button

## calcite-card

N/A

## calcite-checkbox

### Props

* `disabled` -> description reads as being set by the component or some other entity
* `focused`/`hovered` [3]
* `hovered` -> description reads as being set by the component or some other entity
* `guid` -> internal
* `value` [2]

## calcite-chip

### Props

* `dismissLabel` [5]
* `value` [2]

## calcite-hex-input

N/A

## calcite-color

### Props

* `hide-channels` -> `channels-disabled` [1]
* `hide-hex` -> `hex-disabled` [1]
* `hide-saved` -> `saved-disabled` [1]

## calcite-combobox-item

### Props

* `anscestors` -> `ancestors`; internal
* `guid` -> internal
* `text-label` -> `label`? similar to `<option>` [5]
* `value` [2]

### Methods

* `toggleSelected(coerce)` -> `toggleSelected(force)`

## calcite-combobox

### Events

* `calciteComboboxChipDismiss` -> internal?
* `calciteLookupChange` -> `calciteComboboxChange` or `calciteComboboxSelectionChange`; internal?

## calcite-date-day

### Props

* `current-month` - internal? only for styling?
* `end-of-range` - internal? only for styling?
* `highlighted` - internal? only for styling? if public, maybe `within-range`?
* `localeData` - internal?
* `range` - internal?
* `range-hover` - internal?
* `start-of-range` - internal? only for styling?

### Events

* `calciteDayHover` - `calciteDateDayHover`; internal?
* `calciteDaySelect` - `calciteDateDaySelect`; internal?

## calcite-date-month-header

### Props

* `localeData` => internal
* `activeDate`/`selectedDate` => internal?

### Events

* `calciteDateSelect` - `calciteDateMonthHeaderSelect`? [8]

## calcite-date-month

### Props

* `hover-range` => different from `range-hover` (date-day)?

### Events

* `calciteActiveDateChange` - [CHECK WHAT THIS IS FOR] `calciteDateMonthSelect`?
* `calciteDateHover` - `calciteDateMonthHover`; internal?
* `calciteDateMouseOut` - `calciteDateMonthMouseOut`; internal?
* `calciteDateSelect` - `calciteDateMonthSelect`

## calcite-date

### Props

* `no-calendar-input` => `calendar-disabled` [1]

## calcite-dropdown-group

### Props

* `group-title` => `heading` [10]

### Events

* `calciteDropdownGroupRegister` - internal
* `calciteDropdownItemChange` - needed? seems to be re-emitting the handle event

## calcite-dropdown-item

### Props

* `href` - pass anchor child instead? [12]

## calcite-dropdown

### Props

* `calciteDropdownClose`/`calciteDropdownOpen` [4]

## calcite-fab

### Props

* `text-enabled` [1]

## calcite-filter

N/A

## calcite-flow

N/A

## calcite-graph

N/A

## calcite-handle

### Props

* `text-title` - `intl-title`? [5]

## calcite-icon

N/A

## calcite-inline-editable

has custom and pass-through attributes [7]

### Props

* `controls` - `controls-enabled`
* `editing-enabled` - `editable` [1]

## calcite-input-message

has custom attributes [7]

## calcite-input

has custom and pass-through attributes [7]

### Props

* `autofocus` - `auto-focus` - I know this maps to the native input's option, but other auto-x props have a hyphen.
* `clearable` [1]
* `prefix-text` - `prefix`
* `suffix-text` - `suffix`

## calcite-label

has custom attributes [7]

### Events

* `calciteLabelFocus` - internal? If not, need to add other focus-related events

## calcite-link

N/A

## calcite-loader

### Props

* `no-padding` - `space-disabled` (consistent w/ label, checkbox, radio-button) [1]

## calcite-modal

[18]

### Props

* `background-color` - `content-background-color` or something to give context?
* `disable-escape` - `disable-close-on-escape` [1]
* `firstFocus` - use `setFocus` instead [6]
* `no-padding` - `content-spacing-disabled`, `spacing-disabled` (consistent w/ label, checkbox, radio-button) [1]

### Events

* `calciteModalClose` & `calciteModalOpen` [4]

### Methods

* `focusElement(el)` -> could user call focus on `el`? [6]

## calcite-notice

### Events

* `calciteNoticeClose` & `calciteNoticeOpen` [4]

### Slots

* `notice-link` - `link`
* `notice-message` - `message`
* `notice-title` - `title`

## calcite-option-group

### Props

* `label` [5]

## calcite-option

N/A

## calcite-pagination

### Props

* `num` - `max-items` (consistent w/ dropdown & combobox)
* `text-label-next` - `intl-next`
* `text-label-previous` - `intl-previous`

### Events

* `calcitePaginationUpdate` - `calcitePaginationChange`? [11]

## calcite-panel

### Props

* `menu-open` [18]
* `show-back-button` - `back-enabled`, `back-button-enabled` [1]

### Events

* `calcitePanelDismissedChange` - `calcitePanelCloseClick` based on the description and comparing w/ the back-click event

## calcite-pick-list-group

### Props

* `group-title` - `heading` [10]

## calcite-pick-list-item

### Props

* `value` [2]

### Methods

* `toggleSelected(coerce)` - `toggleSelected(force)`

### Events

* uses abstract List events [8]

## calcite-pick-list

### Props

* `filter-enabled` - `filterable` [1]
* `multiple` - `multiple-enabled` or `selection-mode=single|multi` [1]

### Methods

* `getSelectedItems` - replace w/ prop or do we rely more on methods? This would also apply to `select`.

### Events

* uses abstract List events [8]

## calcite-popover-manager

### Props

* `auto-close` - `auto-close-enabled`, `auto-closable`? [1]

## calcite-popover

### Props

* `close-button` - `closable`, `close-button-enabled` [1]
* `label` [5]
* `open` [18]

### Methods

* `toggle(open)` - replace w/ `open`/`close` or need to add these too? [4]

### Events

* `calcitePopoverClose` & `calcitePopoverOpen` [4]

## calcite-progress

### Props

* `reversed` - `direction` or use `dir` (unless it affects text)?
* `text` - replace w/ default slot?

## calcite-radio-button-group

N/A

## calcite-radio-button

### Props

* `focused`/`hovered [3]
* `guid` -> internal
* `value` [2]

### Events

* `calciteRadioButtonFocusedChange` - internal?; `calciteRadioButtonFocus`/`calciteRadioButtonBlur` or general calcite focus event?

## calcite-radio-group-item

N/A

## calcite-radio-group

N/A

## calcite-radio

### Props

* `focused`/`hovered` [3]

## calcite-rating

### Props

* `display-value` - `value-displayable`, `display-value-enabled`, `display-enabled` [1]
* `read-only` - replace w/ `mode` prop or similar? [16]

## calcite-scrim

N/A

## calcite-select

### Props

* `label` [5]

## calcite-shell-center-row

N/A

## calcite-shell-panel

### Events

* `calciteShellPanelToggle` [4]

## calcite-shell

N/A

## calcite-slider

### Props

* `has-histogram` - internal? used for styling? [3]
* `label-handles` [1]
* `label-ticks` [1]
* `ticks` - `ticked`, `ticks-enabled` [1]
* `value` [2] - would this need to support an array when min/max provided?

### Events

* `calciteSliderUpdate` - `calciteSliderChange` or `calciteSliderInput`?

## calcite-sortable-list

### Events

* uses general List event [8]

## calcite-split-button

### Props

* `dropdown-label` [5]
* `primary-text` - looks very similar to `primary-label` [5]

### Events

* `calciteSplitButtonPrimaryClick`/`calciteSplitButtonSecondaryClick` - consolidate into single click w/ a type? somewhat related to [4]

## calcite-stepper-item

### Props

* `error`, `complete` - coalesce into a `status=complete|error` prop (possibly add `idle` too)?
* `error` - would devs need to access details about the error? related to ☝

### Events

* `calciteStepperItemKeyEvent` - internal
* `calciteStepperItemRegister` - internal

## calcite-stepper

### Methods

* `prevStep` - `previousStep` (consistent w/ pagination, tip-manager)

### Events

* `calciteStepperItemChange` - `calciteStepperChange`

## calcite-switch

### Props

* `value` [2]

## calcite-tab-nav

### Events

* `calciteTabChange` -> `calciteTabNavChange` [8]

## calcite-tab-title

### Props

* `tab` -> `label` or similar

### Methods

* `getTabIndex` -> internal?

### Events

* `calciteTabsActivate` -> `calciteTabTitleActivate` or (select)

## calcite-tab

### Props

* `tab` -> `label` or similar

### Methods

* `getTabIndex` -> internal?

## calcite-tabs

N/A

## calcite-tile-select-group

N/A

## calcite-tile-select

### Props

* `focused` [3]
* `show-input` - `input-enabled` [1]
* `value` [2]

## calcite-tile

### Props

* `description` - `summary` [10]
* `embed` - `embedded` or `appearance=embedded` [16]
* `focused` [3]

## calcite-tip-group

### Props

* `group-title` - `heading` [10]

## calcite-tip-manager

[18]

### Props

`closed` - doc is incorrect

### Events

* `calciteTipManagerToggle` [4]

## calcite-tip

### Props

* `non-dismissible` - `fixed`, `static`, `floating` [1]

### Slots

* `thumbnail` - when to use this vs `image` or `icon`?

## calcite-tooltip-manager

N/A

## calcite-tooltip

### Props

* `label` [5]
* `open` - method vs prop [add note]

## calcite-tree-item

N/A

## calcite-tree

### Props

* `lines` - `indentation` or something more contextual
* `selection-mode` [16]

## calcite-value-list-item

Same as pick-list-item

## calcite-value-list

Same as pick-list