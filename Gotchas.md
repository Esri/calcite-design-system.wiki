---
tags: [gotchas, dev]
---

## DOM

### Directly setting value on a native input doesn't always achieve the same result as typing into it

Case in point: `calcite-input-number`.  `<input type="number">` used standalone will keep track of and display incomplete values typed into the input.  In `calcite-input-number`, which renders a hidden `<input type="number">` element, setting the value of that hidden input directly to an incomplete number value like "-" will _not_ set the hidden input's `value` property to `-`, but more importantly, because it is hidden and can't be directly typed into, it will not track that the `-` character was typed into it, so it will not trigger a validation error when the form it's contained within is submitted.

<img width="1016" height="765" alt="Native Number Input Incomplete Value Illustration" src="https://github.com/user-attachments/assets/1d84ecc1-189a-4301-a56f-f2b902f83a45" />

## Events

### Canceling pointer events prevents mouse events from emitting

The [following CodePen](https://codepen.io/jcfranco/pen/xbgRVxd?editors=1000) demonstrates how cancelation affects related mouse events.

> [!CAUTION]
> Avoid canceling (`preventDefault()`) pointer events in components, as doing so can prevent related mouse events from being emitted.
