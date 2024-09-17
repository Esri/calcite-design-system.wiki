# CalciteInputSearch

- New component `calcite-input-search` in order to setup the input as a search.
- Similar to `calcite-input-text` but with type of `search` and some more slots.
- This component could replace `calcite-filter` in the future if we have a filtering utility.
- Configured to look like https://codepen.io/driskull/pen/ZEddGPx?editors=100

```html
<calcite-input-search placeholder="Enter your region"></calcite-input-search>
```

## Properties

### Properties consistent with `calcite-input-text`

- alignment: Extract<"start" | "end", Alignment> = "start"; // do we need alignment? its on input-text.
- autocomplete: string;
- clearable: boolean; // do we need this one? Wouldn't a search always be clearable?
- disabled: boolean;
- form: string;
- icon: IconNameOrString; // do we need icon? its on input-text. We could always just set this to the search icon if not needed.
- iconFlipRtl: boolean;
- label: string;
- loading:boolean;
- maxLength: number;
- messageOverrides: { label: string; clear: string; };;
- minLength: number;
- name: string;
- ~~pattern~~: string; // don't need this one from `calcite-input-text`. values are determined from a click or set by the end user.
- placeholder: string;
- prefixText: string;
- readOnly = false; // needed?
- required = false;
- scale: Scale;
- status: Status = "idle";
- suffixText: string;
- validationIcon: IconNameOrString | boolean;
- validationMessage: string;
- readonly validity;
- value: string; // the value of the selected auto complete item.

#### Global attributes supported

- autofocus: boolean; // global attribute
- enterkeyhint: boolean; // global attribute
- inputmode: boolean; // global attribute

## Events

- calciteInputSearchTextChange: EventEmitter<void>; // Fires each time a new value is typed and committed.
- calciteInputSearchTextInput: EventEmitter<void>; // Fires each time a new value is typed.

## Methods

- selectText()
- setFocus()

## Questions

- The `icon` prop could be locked to `search` or be configurable. I would say set to `search` by default though.
- Always make `calcite-input-search` clearable? Or have a prop?
- `calcite-input-text` only has a slot for one action. I would prefer if we have slots for `actions-end` and `actions-start` in order to support all UI use cases. We could make `calcite-input-search` have these slots instead. Thoughts?
