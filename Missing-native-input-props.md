List of native input attributes that are not provided in `calcite-input`. We have recieved requests to "pass through" some attributes by adding `@Prop`s.

## Requested
- `multiple` (Matt Priour)
- `autofill` (Matt Priour)
- `pattern` (Matt Priour)
- `accept` (Matt Priour and Noah Mulfinger)
- `autocomplete` (Daniel Lewis)


## Won't add
- `width` (type="image)
- `height` (type="image)
- `src` (type="image)
- `alt` (type="image)
- `dirname` (we have RTL)
- `checked` (we have separate components for radio/checkbox)

## Possible?
- `capture`
- `form`
- `formaction`
- `formenctype`
- `formmethod`
- `formnovalidate`
- `formtarget`
- `list`
