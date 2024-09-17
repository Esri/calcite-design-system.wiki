# CalciteAutocompleteItem

- Similar to `dropdown-item`, `combobox-item` `list-item`, etc. Maybe we should start sharing some more code inbetween these items?

```html
<calcite-autocomplete-item value="1" heading="Redlands, CA"></calcite-autocomplete-item>
```

## Properties

- description: string;
- disabled = false;
- icon: IconNameOrString; // or do we do icon-start and icon-end? Or do we do slots for content? iconPosition?
- iconFlipRtl = false;
- selected = false;
- heading: string;
- value!: any;
- label: any;

## Events

- calciteAutocompleteItemChange: EventEmitter<void>; // Fires whenever the component is selected or unselected.

## Methods

- None

## Questions

1. Should we have a heading/description or just use slotted text?
2. How do we handle content icons?
3. Would we ever support slotted actions here? I would suspect not.
