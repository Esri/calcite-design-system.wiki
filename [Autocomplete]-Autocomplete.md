# CalciteAutocomplete

- Internally uses a new `calcite-input-search` component.
- When the input is clicked or ArrowUp/ArrowDown the component is opened. (open=true)
- Users perform some async search when the `calciteAutocompleteTextInput` event fires, populate the autocomplete list and open it if needed.

## Proposed HTML

```html
<calcite-autocomplete open scale="m" value="1" input-value="Redlands, CA">
  <calcite-autocomplete-item value="1" heading="Redlands, CA"></calcite-autocomplete-item>
  <calcite-autocomplete-item value="2" heading="Redlands, CO, USA"></calcite-autocomplete-item>
  <calcite-autocomplete-item value="2" heading="Redlands, Dorset, England, GBR"></calcite-autocomplete-item>
  <calcite-autocomplete-item value="2" heading="Redlands, Wiltshire, England, GBR"></calcite-autocomplete-item>
</calcite-autocomplete>
```

## Properties

All of the properties from `calcite-input-search` plus these additional properties:

- value: string; // the value of the selected auto complete item.
- inputValue: string; // the input text value.
- open: boolean;
- overlayPositioning: OverlayPositioning = "absolute";
- placement: Placement;
- flipPlacements: FlipPlacement[];
- messageOverrides: { label: string; clear: string; };
- maxItems: number; // would we need this? A user would control how many items but this would control scrolling.

## Events

- calciteAutocompleteTextChange: EventEmitter<void>; // Fires each time a new value is typed and committed.
- calciteAutocompleteTextInput: EventEmitter<void>; // Fires each time a new value is typed.
- calciteAutocompleteChange: EventEmitter<void>; // Fires each time an autocomplete item is clicked.
- calciteAutocompleteBeforeClose: EventEmitter<void>;
- calciteAutocompleteClose: EventEmitter<void>;
- calciteAutocompleteBeforeOpen: EventEmitter<void>;
- calciteAutocompleteOpen: EventEmitter<void>;

## Methods

- selectText()
- setFocus()

## Slots

- Default: A slot for adding `calcite-autocomplete-item` elements.

# Questions

- Handle use case: https://developers.arcgis.com/javascript/latest/sample-code/sandbox/?sample=widgets-search-multiplesource
  - Not sure how to best handle the `Use current location` case.
    - I think this UI could be revisted to move this outside of a dropdown below the input.
    - Could be handled from an action on the left maybe.
    - If we do want to go this route, we would add another slot for this kind of content.
- dropdown has `closeOnSelectDisabled` would we ever need that?
