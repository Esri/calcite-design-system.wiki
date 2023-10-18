

### calcite-dropdown-item

calcite-dropdown-item roles
- `selection-mode:single` should have `role="menuitemradio"` and use `aria-checked`, and
- `selection-mode:multi` should have `role="menuitemcheckbox"` and use `aria-checked`
- `selection-mode:none` shouldn't have a role or any aria-select/checked status.

Source: [How Not To Misuse ARIA States, Properties and Roles](https://www.levelaccess.com/how-not-to-misuse-aria-states-properties-and-roles/)
