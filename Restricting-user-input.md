---
tags: [draft, conventions, components, development]
---

<img src=https://img.shields.io/badge/draft-aaa>

Restricting user input **outside of native form control contexts** can lead to unexpected behavior and isn’t always necessary. To provide greater flexibility, we leave it up to developers to prevent input when needed, allowing for more control over specific use cases.

## Considerations

1. Handling of data pasted, autofilled by browser extension or populated by a database
    - data would be stripped without user knowledge
2. Assuming user text workflows – related to 1, but some users might be working with an existing piece of text that can be edited down to the desired input

## Exceptions

- When component adheres to native form control + max-length constraints
- When input is restricted to a deterministic range of values (e.g., hex color characters)

## Related issues

- https://github.com/Esri/calcite-design-system/issues/10692#issuecomment-2458352241
- https://ux.stackexchange.com/a/152270