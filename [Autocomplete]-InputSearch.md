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

- autocomplete: string;
- disabled: boolean;
- form: string;
- icon: Boolean | IconNameOrString = true; // renders search icon when true
- iconFlipRtl: boolean;
- label: string;
- loading:boolean;
- maxLength: number;
- messageOverrides: { label: string; clear: string; };;
- minLength: number;
- name: string;
- pattern: string; // not on autocomplete
- placeholder: string;
- prefixText: string;
- readOnly = false; // not on autocomplete
- required = false;
- scale: Scale;
- status: Status = "idle";
- suffixText: string;
- validationIcon: IconNameOrString | boolean;
- validationMessage: string;
- readonly validity;
- value: string;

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

## Slots

- actions-start
- actions-end
