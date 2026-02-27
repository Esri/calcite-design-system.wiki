---
tags: [gotchas, dev]
---

# Gotchas

## Directly setting value on a native input doesn't always achieve the same result as typing into it

Case in point: `calcite-input-number`.  In `calcite-input-number`, which renders a hidden `<input type="number">` element, setting the value of that hidden input directly to an invalid number value like "-" will _not_ set the hidden input's `value` property to `-`, but more importantly, because it is hidden and can't be directly typed into, it will not track that the `-` character was typed into it, so it will not trigger a validation error when the form it's contained within is submitted.


## DOM